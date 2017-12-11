## SSH (but better to use native ssh connection settings [SSH connection](https://github.com/fastogt/fastonosql/wiki/Redis#ssh-connection)): 
### copy package:
`scp fastoredis-1.12.1-x86_64-a06bc0b.tar.gz alex@sshhost:/tmp`
### login to remote server via ssh protocol
`ssh -X alex@sshhost`
### extract sources
`tar -xvf /tmp/fastoredis-1.12.1-x86_64-a06bc0b.tar.gz`
### start application <br>
`./fastoredis-1.12.1-x86_64-a06bc0b/opt/fastoredis/bin/fastoredis`