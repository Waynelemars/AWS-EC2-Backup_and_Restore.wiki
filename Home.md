output WELCOME TO BACKINGUP FUNCTION YOU ARE STARTING TO BACK UP EC2 INSTANCE i-061a01dca27253a52 NOW
step 0:step 0 connect to aws using connector.rb {:region=>"us-east-1", :access_method=>"api_key", :access_key=>"AKIAJ67PW2TSRIPL52AA", :secret_key=>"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"}
step1:take a snapshot on some specific volumeXs from backup instance step 1.1: Only take root volume snapshot
step 1.1.1 creating "Name" tag on snapshot snap-084aa51d3dd902bd3
step 1.1.2 creating "Time" tag on snapshot snap-084aa51d3dd902bd3
step 1.1.3 creating "EC2-instanceID" tag on snapshot snap-084aa51d3dd902bd3
step 1.1.4 creating "EC2-instanceID" tag on snapshot snap-084aa51d3dd902bd3
step 1.1.5 creating "Snapshot from Volume" tag on snapshot snap-084aa51d3dd902bd3
step 1.2: Only take block volumes snapshot
WELCOME TO RESTORE FUNCTION
YOU ARE STARTING TO RESTORE EC2 INSTANCE i-061a01dca27253a52 NOW
step 1: identify the snapshots from EC2 instance i-061a01dca27253a52
step 1.1: identify the boot volume snapshot from EC2 instance i-061a01dca27253a52
step 1.1: boot_volume_snapshots from the EC2 instance was snap-030becfa1bfbec989
step 1.1: Identify the block volume snapshots from EC2 instance i-061a01dca27253a52
step 1.1: complete
step 2: create volumes from snapshots
step 2.1: only create boot volume
step 2.1.1 creating "Previous root volume attached to EC2 instance" tag on volume vol-0a39654e3288b828c
step 2.2: create block volumes
step 3: "Launch a new instanceX" and "stop it" and "detach the root volume"
step 3.1: start to create new instance X
instanceX: i-03ee69211fdcbd28d is running
step 3.2: stop instance X: i-03ee69211fdcbd28d
step 3.2: stop instance X: i-03ee69211fdcbd28dwas completed
step 3.3: detach the root volume of instanceX: vol-0c457ea22a4bf8ed3
step 3.3: Root volume of instanceX: i-03ee69211fdcbd28d was detached
step 4: Attach the volume to restored instanceX: i-03ee69211fdcbd28d
step 4.1: Attach root volume to instanceX: i-03ee69211fdcbd28d
step 4.1: boot volume to restored instance attached
step 4.2: Attaching block volume to instanceX: i-03ee69211fdcbd28d
step 4.2: All block volumes attached
Restore completed
You have successfully restored from EC2 instance:i-061a01dca27253a52 to EC2 instance: i-03ee69211fdcbd28d
Welcome
Welcome to your wiki! This is the default page we've installed for your convenience. Go ahead and edit it.
Wiki features
This wiki uses the Markdown syntax.
The wiki itself is actually a git repository, which means you can clone it, edit it locally/offline, add images or any other file type, and push it back to us. It will be live immediately.
Go ahead and try:
$ git clone https://Wayne-@bitbucket.org/Wayne-/ec2_backup_and_restore.git/wiki
Wiki pages are normal files, with the .md extension. You can edit them locally, as well as creating new ones.
Syntax highlighting
You can also highlight snippets of text (we use the excellent Pygments library).
Here's an example of some Python code:
def wiki_rocks(text):
    formatter = lambda t: "funky"+t
    return formatter(text)
You can check out the source of this page to see how that's done, and make sure to bookmark the vast library of Pygment lexers, we accept the 'short name' or the 'mimetype' of anything in there.
Have fun!