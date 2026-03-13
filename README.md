#!/usr/bin/env python3 
import requests 

APT_URL = "https://api.abuseipdb.com/api.abuseipdb.com/api/v2/check"
API_KEY = "YOUR_API_KEY" 

def check_ip(ip):
  headers = {"Key": API_KEY, "Accept": "application/json"}
  params = {"ipAddress": ip, "max AgeInDays": 90}

  response = requests.get(API_URL, headers=headers, params=params)
  data = response.json()

  if "data" in data: 
      print(f"IP: {ip}") 
      print(f"Abuse Score: {data['data']['abusConfidenceScore']}")
      print(f"Country:{data['data']['countryCode']}")
      print(f"Domain: {data['data']['domain']}")

  else:
      print("Error retrieving data") 

 if__name__ == "main":
   ip = input("Enter IP to check")
   check_ip(ip)
