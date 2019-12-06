This should help you to troubleshoot your problems


## How to debug Circle CI with ssh
<details>
  <summary>Click for the step by step guide</summary>
  
  ### Rerun the job with SSH

  1. Log into the CircleCI dashboard *(if you haven’t already)*
  2. Click the FAILED job
  3. Click the down button on the top right portion of the dashboard then select Rerun job with SSH to kick off the build.

  ![](https://circleci.com/blog/media/2019-02-26-amr-re-run-with-ssh.jpg)

  The image below shows an example of the access details the developer must use to access the resource via SSH.

  ![](https://circleci.com/blog/media/2019-02-26-amr-ssh-details.jpg)

  The SSH access details are provided at the end of the build:

  ```bash
  ssh -p 64535 100.27.19.200
  ```

  [Detailed Description on further stelps on CircleCi](https://circleci.com/blog/debugging-ci-cd-pipelines-with-ssh-access/)
</details>