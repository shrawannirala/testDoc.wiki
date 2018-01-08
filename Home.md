## POC
- mohammed.ibrahim@practo.com
- shrawan.nirala@practo.com
- abhinav.prakash@practo.com

## Product Documentation:
https://github.com/practo/search-indexer/wiki/Scheduler-Integration

## Notes Before deployment:
- This deployment doc is only for production/ubuntu servers. Not applicable for local deployment.
- Please do not deploy whenever a scheduled job is running.
- Please ensure that the build is passing before deployment.
- Ensure that maven is available in the box `mvn --version`.

## Deployment
1. Log-in into box where cerebro-tasks has to be deployed.
2. If doing it for the first time then proceed with following steps: else go to next step:
    - `mkdir -p /home/ubuntu/www`
    - `cd /home/ubuntu/www`
    - `git clone git@github.com:practo/cerebro-crons.git`
    - `cd cerebro-crons`
    - `git checkout cron`
    - `cp ./env.sh.sample /home/ubuntu/cerebro-tasks-prod-config.sh`
    - Substitue the values in env file: `vi /home/ubuntu/cerebro-tasks-prod-config.sh`
    - Add the below code from deployment script to a new file `vi /etc/init/cerebro-tasks.conf`
3. Cd into cerebro-crons `cd /home/ubuntu/www/cerebro-crons` repo.
4. git pull
5. Update the environment keys:
    - vimdiff ./env.sh.sample /home/ubuntu/cerebro-tasks-prod-config.sh
6. Run below commands
    - `export CI_DEPLOY_KEY='your_github_oauth_token_here'`
    - `export CI_DEPLOY_USER='your_github_handle_here'`
    - `source /home/ubuntu/cerebro-tasks-prod-config.sh`
    - `mvn clean package --settings=settings.xml -DskipTests -Dfindbugs.skip=true`
7. If build fails then please fix the error(s) and start from step 4 again.
8. If build is successful then run the following: [ALERT]
    - cd into cerebro-task `cd /home/ubuntu/www/cerebro-crons` repo
    - `sudo service cerebro-tasks stop`
    - `mkdir -p ./prod_instance`
    - `rm ./prod_instance/cerebro-cron-executable.jar`
    - `cp ./target/cerebro-cron-executable.jar ./prod_instance/cerebro-cron-executable.jar`
    - `sudo service cerebro-tasks start`

## Deployment scripts:
```bash
# Ubuntu upstart file at /etc/init/cerebro-tasks.conf

respawn
respawn limit 15 5

start on runlevel [2345]
stop on runlevel [06]

script
    su - ubuntu -c "cd /home/ubuntu/www/cerebro-crons && source /home/ubuntu/cerebro-tasks-prod-config.sh && java -Dspring.profiles.active=production -Xmx2G -XX:+UseG1GC -jar /home/ubuntu/www/cerebro-crons/prod_instance/cerebro-cron-executable.jar" >>  /var/log/practo/cerebro-tasks.log
end script

```