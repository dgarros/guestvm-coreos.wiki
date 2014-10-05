# Under construction

docker run -d -p 9000:9000 -p 514:10514/udp -p 12201:12201 -e "GRAYLOG2_PASSWORD=<password>" sjoerdmulder/graylog2

Wait some time if this is the first time

Log on to http://<extrenal IP of the guest VM>:9000

login : admin 
password : <up to you>

Need to create a 

System / input /
or 
http://st-pdt-opus-48p-02-em1:9000/system/inputs

Select "Syslog UDP" on the drop down list
Create Input 

On the form 

name : Syslog UDP 10514
port : 10514 
other are up to you


Junos Config

`set system syslog host <external IP> any any  `
`set system syslog host <external IP> explicit-priority  `
`set system syslog host <external IP> structured-data  `

