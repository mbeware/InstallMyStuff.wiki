- #Linux #List all #installedapps #InstallMyStuff
	- nala history
	- nala list --installed ou --nala-installed
	- aussi dans le fichier  /var/log/apt/history.log (et les .gz)
		- Les entrées identifiée avec Requested-By: mbeware (1000)
			- Les *entrées* qui n'ont pas "*__automatic__*" sont celle qui ont été demandée à la ligne de commande.
				- Ex : install python3-pip
					- Start-Date: 2024-02-09  19:26:52
					  Requested-By: mbeware (1000)  
					  Install: libpython3-dev:amd64 (3.10.6-1~22.04, *__automatic__*), python3-wheel:amd64 (0.37.1-2ubuntu0.22.04.1, *__automatic__*), python3-dev:amd64 (3.10.6-1~22.04, *__automatic__*), libpython3.10-dev:amd64 (3.10.12-1~22.04.3, *__automatic__*), *python3-pip:amd64 (22.0.2+dfsg-1ubuntu0.4)*, python3.10-dev:amd64 (3.10.12-1~22.04.3, *__automatic__*), libexpat1-dev:amd64 (2.4.7-1ubuntu0.2, *__automatic__*), libjs-sphinxdoc:amd64 (4.3.2-1, *__automatic__*), libjs-underscore:amd64 (1.13.2~dfsg-2, *__automatic__*)  
					  End-Date: 2024-02-09  19:26:55  
			- [installList.py](../assets/installList_1707699207907_0.py)
				- encore bugs. Semble se perdre dans l'extraction des infos...
				-
		-
