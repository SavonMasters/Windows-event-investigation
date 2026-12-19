# Windows-endpoint-investigation

		
                                                  	Window’s event investigation 

Title: Window’s event investigation
Date: 12/01/2026
Analyst: Savon Masters  

				                                                      	Summary 

I investigated a windows security event alert for a user being created to the system. I tried to come to a conclusion if the event was real or false. 


			                                                    		Investigation

![image alt](https://github.com/SavonMasters/Windows-endpoint-investigation-/blob/7ddaaa437e0505473651cd3076ea5bb3cff43280/Screenshot%202026-12-01%20165448.png)
![image alt](https://github.com/SavonMasters/Windows-endpoint-investigation-/blob/afe570b2bf59968a3fa3faa1f2a31a3a82393e2a/Screenshot%202026-12-01%20164621.png)
![image alt](https://github.com/SavonMasters/Windows-endpoint-investigation-/blob/d04c1cd1d445aeaab3d73cebb34d29333bd59578/Screenshot%202026-12-01%20165647.png)
 
I first started at the beginning of the logs and saw two events for “process creation 4688”. Inside the first process creation event the account “admmig” ran the command named “CreateHiddenAccount_upx_v0.2.exe  -u 3teamssixf -p Passw0rd” and in the second log the command was named “netdom query pdc”. By taking research online I was able to see that “CreateHiddenAcount” command is used to create a hidden account and that “netdom query pdc” was used to search for the domain controller for the computer.

![image alt](https://github.com/SavonMasters/Windows-endpoint-investigation-/blob/d04c1cd1d445aeaab3d73cebb34d29333bd59578/Screenshot%202026-12-01%20165647.png)
I secondly went to the “SAM 4656” log that was next to the process creation log. I can make a realization that the “netdom query pdc” command came back with the information that the SAM was the domain controller and once obtained access to the SAM the attacker used the SAM to go in the LSASS file and create an user.


![image alt](https://github.com/SavonMasters/Windows-endpoint-investigation-/blob/d72c79d3de51536163894ffd7b76bedffed14948/Screenshot%202026-12-01%20170920.png)
I thirdly went in to “security group management 4728” and “user account management 4720” logs and saw that a user with the security ID “S-1-5-21-2721507831-1374043488-2540227515-1008” was added to a security group and that a user “3teamssixf$” was created with the same security ID. The account was created with not needing a password and as a normal account. 

![image alt](https://github.com/SavonMasters/Windows-endpoint-investigation-/blob/4c7168d5b1a99fecfc0ea8b52133892be828fdc5/Screenshot%202026-12-01%20171855.png)
![image alt](https://github.com/SavonMasters/Windows-endpoint-investigation-/blob/b4d320ba36c4eefd5b5f410d102bc35684c7290f/Screenshot%202026-12-01%20171701.png)
I fourthly went into the “user account management 4722”, “user account management 4738”, and “user account management 4722” logs and registered that the attacker enabled the account, changed that account so that it would now need a password, and then changed the account password based on their respective numbers. 

![image alt](https://github.com/SavonMasters/Windows-endpoint-investigation-/blob/36757ad8d334c071bb049be0448bb6b6a2657261/Screenshot%202026-12-01%20173558.png)
I fifthly went into the “security group management 4732” log and reviewed that the attacker added the account based on the security ID to the administrators group.

![image alt](https://github.com/SavonMasters/Windows-endpoint-investigation-/blob/aa86ae06e8aea563de814ee9c9418058439c10e4/Screenshot%202026-12-01%20174247.png)
![image alt](https://github.com/SavonMasters/Windows-endpoint-investigation-/blob/2cde6b33169e83318b34b99b19fc7c6ae18f784a/Screenshot%202026-12-01%20174058.png)
![image alt](https://github.com/SavonMasters/Windows-endpoint-investigation-/blob/eb35afafad58668bdbf2a8d3c7b368427f520530/Screenshot%202026-12-01%20174040.png)
I sixthly went into the “SAM 4656” logs and saw that finally after the attacker took control of SAM, the attacker used it to remove the account from the security group, delete the account and delete SAM. In the logs "security group management 4733”, “security group management 4729”, “user account management 4726”, and “other object access events 4660” logs you can click through and see these events happening.


						Conclusion 

I came up with the decision that a hidden user was created and the alert was real. The attacker obtain access to the “admmig” account used the command “CreateHiddenAccount_upx_v0.2.exe  -u 3teamssixf -p Passw0rd” to create the “3teamssixf$” account and used SAM to create the account into the windows system and elevate their privileges and deleted the account once he was all completed.  

						IOCS

The account “admmig” using the command “CreateHiddenAccount_upx_v0.2.exe  -u 3teamssixf -p Passw0rd”.
The command “netdom query pdc” being ran to separate who was the domain controller of the computer. 
The account “3teamssixf$’ being created with the security ID “S-1-5-21-2721507831-1374043488-2540227515-1008”. 
The account “3teamssixf$’being given elevated privileges and added to the administrators group. 
The account “3teamssixf$” being removed from security groups and deleted after it had been used. 
The SAM being deleted just having been used. 


					Recommendations 

Reset the “admmig” accounts credentials so the attacker can not access the account in the future. 
Take a deep viewing of the system to make sure the “3teamssixf’ was removed from the security groups and was deleted. 
Create an alert for when administrators accounts used disreputable commands. 

					Things I learned

 A standard way to decide if the pieces of a windows events are part of an investigation. 
The collection of event codes exposing the attackers path.
Going through commands that are ran and blocking the ones that can be harmful from known posts.



	


