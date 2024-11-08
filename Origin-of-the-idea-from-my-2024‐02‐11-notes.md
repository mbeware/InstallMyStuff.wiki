- list of nala history 2024/02/11
  
- 1 install virt-viewer 2023-12-11 03:24:19 EST 1 mbeware (1000)
  
  ```
   2     install webmin                                    2023-12-11 03:35:02 EST         54    mbeware (1000)  
   3     install vlc                                       2023-12-11 03:35:55 EST         79    mbeware (1000)  
   4     install discord                                   2023-12-11 03:36:29 EST          3    mbeware (1000)  
   5     install google-chrome-stable_current_amd64.deb    2023-12-11 03:55:03 EST          2    mbeware (1000)  
   6     install code                                      2023-12-11 05:40:26 EST          1    mbeware (1000)  
   7     upgrade code                                      2023-12-11 05:48:29 EST          1    mbeware (1000)  
   8     install python3.12                                2023-12-11 05:53:34 EST          4    mbeware (1000)  
   9     install gnome-logs                                2023-12-11 06:40:42 EST          1    mbeware (1000)  
   10    install fsearch                                   2023-12-11 06:52:26 EST          1    mbeware (1000)  
   11    install dropbox_2020.03.04_amd64.deb              2023-12-11 07:49:55 EST          3    mbeware (1000)  
   12    install keepassxc                                 2023-12-11 08:13:36 EST          8    mbeware (1000)  
   13    install deb-get_0.4.0-1_all.deb                   2023-12-11 08:48:13 EST          2    mbeware (1000)  
   14    install sysbench                                  2023-12-22 12:28:12 EST          6    mbeware (1000)  
   15    install powertop                                  2023-12-29 14:04:48 EST          1    mbeware (1000)  
   16    install libsdl2-dev                               2023-12-29 19:02:41 EST         51    mbeware (1000)  
   17    install openshot-qt                               2024-01-28 16:40:00 EST        139    mbeware (1000)  
   18    install mc                                        2024-02-06 12:28:28 EST          2    mbeware (1000)  
   19    install gh                                        2024-02-06 20:19:31 EST          1    mbeware (1000)  
   20    install nfs-common                                2024-02-08 09:25:12 EST          4    mbeware (1000)  
   21    install smartmontools                             2024-02-08 18:52:13 EST          1    mbeware (1000)  
   22    install xinetd                                    2024-02-09 09:17:43 EST          1    mbeware (1000)  
   23    install acme                                      2024-02-09 19:22:59 EST          1    mbeware (1000)  
   24    install python3-pip                               2024-02-09 19:26:52 EST          9    mbeware (1000)  
   25    install make cc65                                 2024-02-09 20:20:55 EST          1    mbeware (1000)  
   26    install clang                                     2024-02-09 20:24:18 EST         22    mbeware (1000)  
   27    install firefox                                   2024-02-11 16:42:39 EST          1    mbeware (1000)
  ```
  

- Tools
  
- fsearch
  
- sudo add-apt-repository ppa:christian-boxdoerfer/fsearch-stable
  
  ```
     sudo nala install fsearch
  ```
  

- logseq
  
- [[webmin](https://webmin.com/)](https://webmin.com/) comme alternative, il y a aussi [[Cockpit](https://cockpit-project.org/)](https://cockpit-project.org/)
  
- curl -o setup-repos.sh https://raw.githubusercontent.com/webmin/webmin/master/setup-repos.sh
  
  ```
     sudo sh setup-repos.sh
     rm setup-repos.sh
     sudo nala install webmin
  ```
  

- nala
  
- ```
     sudo apt install nala
  ```
  

- cargo / rust
  
- curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs/ | sh
  
  ```
     rustup update
  ```
  

- yazi - CLI file manager
  
- ```
     cargo install --locked yazi-fm
  ```




#Linux #List all #installedapps #InstallMyStuff

- nala history
  - nala list --installed ou --nala-installed
    - aussi dans le fichier /var/log/apt/history.log (et les .gz)
      - Les entrées identifiée avec Requested-By: mbeware (1000)
      - Les *entrées* qui n'ont pas "*__automatic__*" sont celle qui ont été demandée à la ligne de commande.
        - Ex : apt install python3-pip...

- ```
  Start-Date: 2024-02-09 19:26:52
  Requested-By: mbeware (1000)
  Install: libpython3-dev:amd64 (3.10.6-1~22.04, automatic), python3-wheel:amd64 (0.37.1-2ubuntu0.22.04.1, automatic), python3-dev:amd64 (3.10.6-1~22.04, automatic), libpython3.10-dev:amd64 (3.10.12-1~22.04.3, automatic), python3-pip:amd64 (22.0.2+dfsg-1ubuntu0.4), python3.10-dev:amd64 (3.10.12-1~22.04.3, automatic), libexpat1-dev:amd64 (2.4.7-1ubuntu0.2, automatic), libjs-sphinxdoc:amd64 (4.3.2-1, automatic), libjs-underscore:amd64 (1.13.2~dfsg-2, automatic)
  End-Date: 2024-02-09 19:26:55
  ```
  

- encore bugs. Semble se perdre dans l'extraction des infos...    
  
  ```python
  import sys
  
  def extract_packages(log_file):
      interesting_packages = set()
  
      with open(log_file, 'r') as f:
          block_started = False
          block = ""
  
          for line in f:
              line = line.strip()
              if line.startswith("Start-Date:"):
                  block_started = True
                  block = ""
              elif line.startswith("End-Date:"):
                  block_started = False
                  if "Requested-By:" in block and "Install:" in block:
                      requested_by_index = block.index("Requested-By:")
                      install_index = block.index("Install:")
                      requested_by_entry = block[requested_by_index:install_index]
                      install_entry = block[install_index:]
  
                      install_lines = install_entry.split(')')
                      for install_line in install_lines:
                          if "automatic" not in install_line:
                              package = install_line.split(":")[0].strip()
                              interesting_packages.add(package)
  
              if block_started:
                  block += line
  
      return interesting_packages
  
  
  if __name__ == "__main__":
      if len(sys.argv) != 2:
          print("Usage: python script.py <log_file>")
          sys.exit(1)
  
      log_file = sys.argv[1]
      packages = extract_packages(log_file)
  
      for package in packages:
          print(package)
  
  ```