# Deploy to AWS Elastic Beanstalk

A Procfile is included in this project that instructs AWS Elastic Beanstalk to start the server.

To deploy to Elastic Beanstalk, an IAM user with the necessary permissions must be created.

## Create IAM User
1. Login to AWS.
2. In the Services dropdown in the top left, search for **IAM** and select the service with the description "Manage access to AWS resources".
3. In the panel on the left side of the screen, under _Access management_, click on "Users".
4. Click on the orange button labeled "Create user".
5. Enter a username and click Next.
6. Under Permissions options, click **Attach policies directly**.
7. In the Permissions policies box below, search and check the following permissions, then click Next.
    - AdministratorAccess
    - AWSElasticBeanstalkMulticontainerDocker
    - AWSElasticBeanstalkWebTier
    - AWSElasticBeanstalkWorkerTier
8. Click the orange button labeled "Create user".
9. You will return back to the IAM users list. On the left panel again, click on "Roles".
10. Click on the orange button labeled "Create Role".
11. Keep the trusted entity type on "AWS service".  In the Use case dropdown below, select **EC2**. Then click Next.
12. Add the same permissions as the ones listed previously, then click Next.
13. Enter a role name and click the orange button at the bottom labeled "Create role".
14. When you return back to the IAM roles list, click on the role you just created.
15. Click on the "Trust relationships" tab. In the Summary box above, there will be an ARN. Copy this ARN (not the Instance profile ARN).
16. In the Trusted entities box, click on "Edit trust policy".
17. In the panel on the right side, click the "Add" button next to "Add a principal".
18. Select the principle type **IAM Roles** and paste the copied ARN into the textfield below. Click on "Add principal."
19. The window will close. Click on the orange button labeled "Update policy" below.

Once an IAM user has been created, the Elastic Beanstalk environment can be created.

## Create Environment
1. In the Services dropdown in the top left, search for **Elastic Beanstalk** and select the service with the description "Run and Manage Web Apps".
2. Click "Create environment".
3. Under Application information, enter an application name. Optionally, under Environment information, enter a custom domain.
4. Under Platform, select **Node.js**. Keep the other settings as default.

We must now upload our project code to the environment.

## Upload Project
1. In the project directory, create a `.zip` archive containing the following:
    - `client`
    - `server`
        - Be sure to keep the `node_modules` folder.
    - `Procfile`
2. Back in AWS, under Application code, select **Upload your code**.
3. Enter a version label and select **Local file**.
4. Click on "Choose file" under Upload application and select the `.zip` archive containing the project code.
5. Keep all other settings as default and click Next.
6. In the Service access box, make sure "Use an existing service role" is selected.
7. In the Existing service roles dropdown, select the role you created.
8. In the EC2 instance profile dropdown, select the role you created, then click Skip to review.
9. At the very bottom, click Submit.
10. The environment will begin deploying the project. This may take a while. The environment will be ready when the Health changes from Pending to Warning.

## Uploading Newer Versions
1. In the environment view, click on the orange button labeled "Upload and Deploy" and repeat the process for uploading the `.zip` archive containing the project.
2. If anything goes unexpectedly, you can click on the "Logs" tab and request logs to view any errors.