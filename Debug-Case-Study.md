# Debug Case Study
                                                                                                                    
  So in the middle of working on my UI/UX milestones, I went to check https://lunary.barrycumbie.com/ to make sure everything still looked okay in production. Sadly, the site wasn't loading... at all. Just the loading icon... spinning ↻                                                                                                            
                                                                                                                    
  On top of that, my most recent GitHub Actions deploy had failed, so I had two problems stacked on top of each other. This debug case study goes over how I figured out what broke, why it broke, and how I unbroke it.
                                                                                                                    
  ## Symptoms     

  Two things were wrong:                                                                                  
   
  1. The production site at `lunary.barrycumbie.com` wasn't responding.                                             
  2. My GitHub Actions deploy workflow hadn't been working since April 2 and when I tried to push on `main` on April 12, it failed.                                           
                  
  When I finally realized this, my first guess was that my Google Cloud credits had run out. That would explain both issues at once, and the mystery would've been solved, but that wasn't the case.
   
  ## Investigation                                                                                                  
                  
  ### Step 1: Check the billing                                                                                     
   
  First thing I did was jump into the GCP billing dashboard to check my credits. I still had $5.61 left of my $50 CIS-486 credit, which is low but not zero. 
 
<img width="900" height="76" alt="Screenshot 2026-04-21 at 7 01 19 PM" src="https://github.com/user-attachments/assets/515a775d-ef9a-48e0-9ac3-a8d9b4e17ab8" />
                                                            
   
  So credits were not the immediate cause, but I was definitely burning through them.
                                                                                                                    
  ### Step 2: Check the VM

  Next I went to Compute Engine to look at my VM. The status said `RUNNING` with a green checkmark. External IP hadn't changed. Everything supposedly fine.                

  But the site was still down, so "running" was clearly not entirely true.                                         
   
  ### Step 3: Try SSH                                                                                               
                  
  I tried SSHing into the VM from my terminal. Nothing. It just hung forever.                                       
   
  Then I tried SSH via the GCP browser console, which is supposed to bypass firewall issues since it tunnels through Google's internal network. Still stuck on "Establishing connection to SSH server..." for like a full minute.                                                                                                                                                  
   
  At this point I knew the VM was in some kind of weird state. It was technically "running" but nothing inside it was responding. Something was either broken or frozen.
                                                                                                                    
  ### Step 4: The serial console                                                                                    
   
  Since SSH was not happening, I pulled up the **Serial port 1 (console)** logs on the VM details page. This shows raw OS-level output without needing SSH to work, which is exactly what I needed.
                                                                                                                    
  I scrolled to the bottom and found the issue:                                                               
<img width="1193" height="24" alt="Screenshot 2026-04-21 at 6 53 47 PM" src="https://github.com/user-attachments/assets/95dec6b2-5b49-4fd9-8637-b68466603b75" />

                                                                                                  
  **OOM killer.** That is Linux's "out of memory, start shutting things down" emergency system. It had killed the Google Ops Agent and was almost certain that it took out my Node app and sshd with it. This made sense, given that my SSH was hanging. My VM had no RAM left to spawn a new SSH session.
                                                                                                                    
  ## Root Cause   

  My VM was an **f1-micro**, which has 0.6 GB of RAM. That had been fine for months when the app was just a simple Express server with MongoDB. But on April 12 I pushed the modular refactor which added:
                                                                                                                    
  - `firebase-admin` SDK (heavier than the old `mongodb` client)                                                    
  - `bcrypt` for password hashing on every login
  - JWT verification middleware                                                                                     
  - All the new controllers and routes                                                                              
   
  Basically, my app's memory footprint exploded. The f1-micro could not keep up. CPU utilization was running at **124% sustained** and memory was maxed out.                                                         
   
  The OOM killer started picking off processes to keep the kernel alive, which is how my site ended up dead while GCP still insisted the VM was "running." Technically the VM was running. However, everything important inside it was not, like my app.
                                                                                                                    
  ## The Fix      

  ### 1. Promote the IP to static (do this before anything else!)                                                           
   
  To resize a VM, you have to stop it first. My external IP was **ephemeral**, which means stopping the VM would release it and I would get a brand new random IP when it started back up. That would have broken:
                                                                                                                    
  - The DNS record for `lunary.barrycumbie.com`
  - The `SSH_HOST` secret in my GitHub Actions deploy workflow
                                                                                                                    
  Obviously, not good. So before touching anything else, I went to **VPC network → IP addresses**, found my ephemeral IP, and promoted it to static. Static IPs are free while they are attached to a running VM, so this did not cost me anything extra, thankfully because I don't have that many credits left. Making this change would allow the IP to survive a stop/start.                                                                                                                        
   
  I almost didn't do this, but after researching it, I read that it's always important to promote your IP to static before you do anything destructive to the VM. If I hadn't done this, I would've had a whole second problem to untangle (DNS update, GitHub secret update, etc.).
                                                                                                                    
  ### 2. Upgrade the machine type

  With the IP locked in, I stopped the VM and edited the machine configuration. GCP recommended `g1-small`, but I found out that that is a legacy first-gen machine type. I went with **e2-small** instead, which has:
                                                                                                                    
  - 2 burstable vCPUs (up from 1)
  - 2 GB RAM (up from 0.6 GB)
  - Newer, faster architecture                                                                                      
  - Actually cheaper than g1-small
                                                                        
<img width="1005" height="85" alt="Screenshot 2026-04-21 at 7 02 40 PM" src="https://github.com/user-attachments/assets/0e0b3431-3160-4581-98e8-6d009b8685cd" />
                                                                                                                  
  Saved the change and started the VM back up.                                                                                    
   
  ### 3. Bring the app back up                                                                                      
                  
  Once the VM was healthy again, SSH actually worked this time. I ran `free -h` to confirm the extra memory was there (1.9 Gi total, 1.4 Gi available).
                                                                                                                    
  But `pm2 list` came back empty. Turns out my previous `pm2 save` had not preserved the process list across the resize, so I had to manually restart the app:
                                                                                                                    
  ```bash         
  pm2 start app.mjs --name lunary
  pm2 save
  ```

  After that, `curl -I http://localhost:3000` returned a 200 and the site was back up in the browser.                 
   
  ## Lessons Learned                                                                                                   
                  
  1. Always promote your external IP to static. Ephemeral IPs will cause a headache as soon as you stop a VM. 
  2. "Running" does not mean healthy. GCP's VM status only tells you if the instance is provisioned. It does not tell you if the guest OS is alive. The serial console logs are where you can check any issues.                             
  3. Code refactors can change your memory usage quickly. For example, adding a few new dependencies took my app from 0.6 GB to getting killed by OOM. I did not think about this when I pushed the refactor. 
                                                                                                                    
  ## What I Would Do Differently

  - Set up memory alerts in GCP so I get notified when RAM usage spikes past some threshold. This is especially important for keeping production site up.                                                                                           
  - Monitor my GCP credit burn more closely, since I am clearly not in a free-tier zone. 