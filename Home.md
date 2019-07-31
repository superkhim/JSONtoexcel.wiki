Welcome to the JSONtoexcel wiki!



import pandas as pd
import json
import requests
url = "https://feeds.citibikenyc.com/stations/stations.json"
#response = urllib.request.urlopen(url)
#data = json.loads(response.read())
json_data = requests.get(url).json()
#response.close()
#data
json_data

json_status = json_data['stationBeanList'][0]['id']
print (json_status)


#test_id = data['stationBeanList']
#print(test_id)


for x in json_data:
    for value in json_data['stationBeanList']:
      print (value["id"], value["stationName"])


readJson = pd.read_json(url, lines =True, orient='records')
print(readJson)
#.to_excel('test.xls')     

