Scanner di porte TCP scritto in Python.

  Uso

  - python main.py -t 192.168.1.1
  - python main.py -t scanme.nmap.org -p 1-1024
  - python main.py -t google.com -p 80,443,8080
  - python main.py -t 10.0.0.1 --banner
  - python main.py -t 192.168.1.1 -v -o risultati.txt
  - python main.py -t 10.0.0.1 --threads 200 --timeout 0.5

  Opzioni

  - -t TARGET — IP o dominio
  - -p PORTS — common, 1-1024, 80,443 (default: common)
  - --timeout — timeout connessione in secondi (default: 1.0)
  - --threads — thread paralleli max 500 (default: 100)
  - --banner — abilita banner grabbing
  - -v — mostra anche porte chiuse
  - -o FILE — salva output su file
