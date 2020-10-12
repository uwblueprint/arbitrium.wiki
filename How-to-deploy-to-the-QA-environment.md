https://qa.cookiemonsterdata.com/


# Frontend

1. Set `REACT_APP_SERVER_QA="https://qa.cookiemonsterdata.com"`
2. Set `REACT_APP_NODE_ENV="qa"`
3. run `scripts/deployQA.sh"

# Backend
1. Go to Google VM instances [Google Cloud VMs](https://console.cloud.google.com/compute/instances?project=decision-io&instancessize=50)
2. Click on `cookie-monster-vm`
3. SSH into the VM (button near the top)
4. sudo su
5. `/usr/local/lsws/cookie-monster/backend`
6. git pull
7. npm install
8. rm app.js
9. cp server.js app.js
10. systemctl restart lsws
