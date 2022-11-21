## EC2
- When you create a new EC2 instance, the security group needs a custom TCP configuration for the port your spring app runs on.
- You can set up a S3 bucket to behave as a web server, you just need to turn on a the web hosting setting in properties and define a bucket policy to allow objects to be fetched.

## S3
- S3 resources need to be set to public, and if you replace a resource with a new version you need to reset the access to public

## Linux Shell
- `wget {url}`: Gets the resource at the url specified and puts it in the current directory
- `nohup {someCommand} &`: runs the specified command in the background so it keeps going when you close your ssh connection
- `ps -A`: returns a list of currently running processes
- `kill {processID}` kills a currently running process