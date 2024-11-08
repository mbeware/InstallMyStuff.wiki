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