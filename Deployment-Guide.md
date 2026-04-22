## Overview
                                                                                                                    
  - **Production** lives on a Google Cloud VM, behind Nginx as a reverse proxy, with SSL from Let's Encrypt. Deploys
   are automated through GitHub Actions whenever I push to `main`.
  - **Development** lives on Render, which auto-deploys straight from my `dev` branch on every push. No GitHub
  Actions involved, it's all handled by Render itself.                                                              
                                                
  This split lets me experiment on `dev` without breaking the live site.                                            
                                                                                                                    
  ## Production (GCP)
                                                                                                                    
  ### 1. The VM                          
                                                                                                                    
  - **Machine type:** e2-small (2 vCPUs, 2 GB RAM)
  - **Zone:** us-west4-a                                                                                            
  - **OS:** Debian-12-Bookworm
  - **External IP:** Static, so it survives stop/start without needing to update DNS or GitHub secrets. See my [Debug Case Study](Debug-Case-Study) for why this matters. 
                                                                                                                    
  I started on an f1-micro but had to bump up to e2-small once the app got heavier. That one is also documented in the case study.                                                                                                   
                                                                                                                    
  ### 2. Nginx (Reverse Proxy + SSL)                                                                                
                                         
  Nginx sits in front of the Node app and handles HTTPS. The config at `/etc/nginx/sites-enabled/lunary` looks like 
  this:                                         

  ```nginx                                                                                                          
  server {
    server_name lunary.barrycumbie.com;                                                                             
                                         
    location / {                                
      proxy_pass http://127.0.0.1:3000;
      proxy_set_header Host $host;                                                                                  
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;                                                  
      proxy_set_header X-Forwarded-Proto $scheme;
    }                     
                                                                                                                    
    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/lunary.barrycumbie.com/fullchain.pem;                                     
    ssl_certificate_key /etc/letsencrypt/live/lunary.barrycumbie.com/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;                                                                
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
  }                                                                                                                 
   
  server {                                                                                                          
    if ($host = lunary.barrycumbie.com) {
      return 301 https://$host$request_uri;                                                                         
    }                                           
    listen 80;
    server_name lunary.barrycumbie.com;                                                                             
    return 404;           
  }                                                                                                                 
  ```
                                   
  Basically:                                                                                                        
  - Port 80 (HTTP) redirects everything to HTTPS
  - Port 443 (HTTPS) proxies requests to the Node app running on localhost:3000                                     
  - SSL is handled by the certs that Certbot drops in `/etc/letsencrypt/live/`   
                                                                            
  ### 3. SSL (Let's Encrypt via Certbot)

SSL certs are from Let's Encrypt and managed by Certbot. I can check them with:                                                                                                                                                   
- `sudo certbot certificates`
- Certs auto-renew, so I mostly don't have to touch this. My current expiry is 2026-07-05.                            
                                                                                                                    
### 4. PM2 (Node Process Manager)          
                                                                                                                    
  PM2 runs the Node app as a long-lived background process and restarts it if it ever crashes. My app shows up as lunary:                                                                                                           
  
`pm2 list`

<img width="677" height="76" alt="Screenshot 2026-04-21 at 9 18 06 PM" src="https://github.com/user-attachments/assets/670f89af-d359-4a25-8f8b-21cc1739dbdf" />
                                                                                                                                             
  The key commands I use:                                                                                           
  ```bash                                                                                                                 
  pm2 start app.mjs --name lunary   # start the app
  pm2 save                          # save the process list so it restarts on reboot                                
  pm2 logs lunary                   # tail the logs
  pm2 restart lunary                # restart after changes
  ```
                                                                                                                    
### 5. Environment Variables                                                                                          
                                                                                                                    
  The app loads env vars from a `.env` file in the app directory `(~/refactored-enigma-devops/.env)`. Current keys:     
                                                
  - `GOOGLE_APPLICATION_CREDENTIALS`: file path to the Firebase service account JSON (used by Firestore)           
  - `JWT_SECRET`: secret key used to sign and verify auth tokens                                                   
  - `ASTRO_API_KEY`: API key for FreeAstroAPI (moon phase data)                                                      
                          
  The `.env` file is not tracked in git, so it has to be set up manually on the VM.                     
                                                                                                                    
### 6. DNS                                                                                                            
                                                                                                                    
  The DNS record for lunary.barrycumbie.com is managed by Dr. Cumbie, not me. It points to the VM's static external IP. If the IP ever changes (which it should not, since it is static now), I would need to let him know so the record gets updated.
                                                                                                                    
## Development (Render)    
                                                                                                                    
  Render is way simpler than the GCP setup. It auto-deploys whenever I push to the `dev` branch.
                                                                                                                    
  - Build command: `yarn`
  - Start command: `node app.mjs`                                                                                    
  - Branch: `dev`                        
  - URL: https://dev-refactored-enigma-devops.onrender.com                                                          
                                                
  Whenever I push to `dev`, Render sees the push, pulls the code, runs `yarn` to install dependencies, then starts the app. No GitHub Actions needed because Render's git integration handles all of it.                                 
   
  Env vars for Render are set in the Render dashboard (not in the repo), same as on GCP.                            
                                                
## CI/CD Pipeline                                                                                                    
                                                                                                                    
  The production deploy is automated through GitHub Actions. The workflow file lives at `.github/workflows/deploy-main-to-gcp.yml` and here is what it does:                                                

  ### Triggers

  ```yaml                                                                                                                                        
  name: deploy-main-to-gcp.yml                                                                                      
                                                
  on:
    push:                                                                                                           
      branches: [main]
    workflow_dispatch:                                                                                              
                                         
  jobs:
    deploy:
      runs-on: ubuntu-latest                                                                                             
  ```
  - Runs automatically whenever I push to main                                                                      
  - Can also be run manually from the Actions tab (workflow_dispatch)
  - Does not run on `dev` pushes, which is the whole point of the split
                                                                                                                    
  ### What it does                                  
                                                                                                                    
  #### Step 1: "Prepare SSH"

It writes my SSH private key to the runner's filesystem and adds the VM's host key to `known_hosts` so the SSH connection trusts it:
                                                                     
  ```yaml                                                                                                                  
  - name: Prepare SSH                                                                                               
    shell: bash
    run: |                                                                                                          
      mkdir -p ~/.ssh                           
      chmod 700 ~/.ssh
                                                                                                                    
      echo "${{ secrets.SSH_PRIVATE_KEY }}" > ~/.ssh/id_rsa
      chmod 600 ~/.ssh/id_rsa                                                                                       
                                                
      # safer than StrictHostKeyChecking=no
      ssh-keyscan -H "${{ secrets.SSH_HOST }}" >> ~/.ssh/known_hosts                                                
      chmod 644 ~/.ssh/known_hosts
  ```
                                                                                                                  
  #### Step 2: "Deploy over SSH"

It SSHes into the VM and runs the actual update:

  ```yaml                                                                                                                  
  - name: Deploy over SSH                                                                                           
    shell: bash
    env:                                                                                                            
      SSH_USER: ${{ secrets.SSH_USER }}         
      SSH_HOST: ${{ secrets.SSH_HOST }}
      APP_DIR:  ${{ vars.APP_DIR }}                                                                                 
      PM2_NAME: ${{ vars.PM2_NAME }}
    run: |                                                                                                          
      ssh -i ~/.ssh/id_rsa -T "$SSH_USER@$SSH_HOST" <<EOF
        set -e                                                                                                      
                                                
        cd "$APP_DIR"                                                                                               
                                                                                                                    
        git reset --hard
        git pull                                                                                                    
        sudo npm ci                      
                          
        pm2 delete "$PM2_NAME" || true          
        pm2 start -f app.mjs --name "$PM2_NAME"
                                                                                                                    
        pm2 save
      EOF                                                                                                            
  ```
                                                                                                                  
  In simple terms:                                                                                                 
  1. cd into the app directory                                                                                      
  2. `git reset --hard` to throw away any local changes on the VM                                                     
  3. `git pull` to grab the latest code from main                
  4. `npm ci` to install dependencies from package-lock
  5. Kill the old PM2 process                                                                                       
  6. Start the new version with PM2
  7. Save the PM2 state so it survives reboots                                                                      
                                         
  ### GitHub Secrets used                                                                                               
                                                
  These are set under **Settings → Secrets and variables → Actions → Secrets** on the repo:                             
                                                                                                                    
  - `SSH_PRIVATE_KEY`: the private key that matches a public key on the VM's authorized_keys
  - `SSH_HOST`: the VM's external IP                                                                                 
  - `SSH_USER`: the Linux username on the VM
                                                                                                                    
  ### GitHub Variables used                         
                                                                                                                    
  These are set under **Settings → Secrets and variables → Actions → Variables**:                                       
   
  - `APP_DIR`: path to the app directory on the VM `(~/refactored-enigma-devops)`                                   
  - `PM2_NAME`: name of the PM2 process (in my case, lunary) 
                          
  Secrets are hidden in logs, variables are not. That is why the IP address is a secret and the app directory is a variable.                                     
                                                                                                                    
  ## Deploy Flow (Putting it All Together)                                                                             
                                                                                                                    
  Here is what happens from the moment I type `git push origin main`:                                                 
                                                
  1. GitHub receives the push.
  2. GitHub Actions sees the workflow file and starts a runner.                                                     
  3. The runner sets up SSH using my private key.
  4. The runner SSHes into the GCP VM.                                                                              
  5. On the VM: `git pull`, `npm ci`, `pm2 restart`.  
  6. Within a few seconds, the new code is live at lunary.barrycumbie.com.                                          
                                                                                                                    
  For dev, the flow is simpler:                                                                                     
                                                                                                                    
  1. `git push origin dev`                                                                                          
  2. Render sees the push, pulls the code, runs the build, restarts the app.                                        
  3. Within a couple minutes, the new code is live at the Render URL.                                               
                                                                                                                    
  ## Troubleshooting                               
                                                                                                                    
  If production ever goes down, my instinct now (thanks to the Debug Case Study) is to check these in order:        
                                                
  1. Is the VM actually responding? Try SSH. If it hangs, the guest OS might be frozen, not dead.                   
  2. Check serial console logs in the GCP Console for the VM. That is where OOM errors and other kernel-level problems show up.       
  3. Check PM2 on the VM (`pm2 list`, `pm2 logs lunary`) to see if the app crashed.                                     
  4. Check Nginx (`sudo systemctl status nginx`, `sudo nginx -t`) to make sure the proxy is up and config is valid.
  5. Check the GitHub Actions run for the latest deploy to see if a push failed before it ever hit the VM.          
                                                  