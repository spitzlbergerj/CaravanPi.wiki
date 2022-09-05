Pythonzugriff auf MariaDB installieren

```
pip3 install mariadb
```



```
#!/usr/bin/python 
import mariadb 

conn = mariadb.connect(
    user="caravanpi",
    password="fd3eMLnnO3E7MFXphAUGusLM21vF0TwvJO9uvjvd",
    host="localhost",
    database="CaravanPiValues")
cur = conn.cursor() 

#retrieving information 
some_name = "Georgi" 
cur.execute("SELECT first_name,last_name FROM employees WHERE first_name=?", (some_name,)) 

for first_name, last_name in cur: 
    print(f"First name: {first_name}, Last name: {last_name}")
    
#insert information 
try: 
    cur.execute("INSERT INTO employees (first_name,last_name) VALUES (?, ?)", ("Maria","DB")) 
except mariadb.Error as e: 
    print(f"Error: {e}")

conn.commit() 
print(f"Last Inserted ID: {cur.lastrowid}")
    
conn.close()
```