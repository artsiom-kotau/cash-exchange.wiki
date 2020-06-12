1. Get page with banks for city
2. Get each row with bank name and send to queue to store
3. If bank exist update check_time
4. At the midnight remove all non-updated banks:
  1. Send to sns event "bank-remove" with bank id
  2. Remove from bank storage, branch storage, cash rate storage
5. When bank save or updated send event to parse the branches
   1. Go to branches page of target bank
   2. Repeat general bank logic for branches 


*Comments:
bank id - relative path on site like bank/<bank_name>/