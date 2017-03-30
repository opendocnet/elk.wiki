# Infrastructure Elasticsearch Logstash Kibana
![Infrastructure Elasticsearch Logstash Kibana](http://i.imgur.com/xGamRNw.png)

## Cheminement de l'information 

- lecture du log
- aiguillage vers HAProxy
- répartition de charge
- logstash shipper : 
  - interception  du message     + écriture dans Redis
- logstash indexer : 
  - lecture depuis Redis + typage du message
  - aiguillage vers HAProxy
- répartition de charge
- écriture sur le cluster ES
- recherche du client
- répartition de charge
- demande prise en charge par Kibana
- recherche exécutée sur le cluster Elasticsearch
