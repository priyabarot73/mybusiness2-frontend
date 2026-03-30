Installations steps: 1- yarn run build 2- pm2 start ecosystem.config.js (file in the root of the project)

Verification and management 1- pm2 list 2- pm2 logs mybusiness-frontend 3- pm2 restart mybusiness-frontend 4- pm2 stop mybusiness-frontend 5- pm2 delete mybusiness-frontend

For production or staging environments, it's good practice to use semantic tags: v1.0.0 → initial release v1.1.0 → new functionality v1.1.1 → bugfix
