```bash
#!/bin/bash
x=1
while [ $x -le 50000 ]
do
  curl -X GET "http://localhost:8080/rocketmix-server/services/hello/world" -H "accept: */*"
  echo "API called $x times"
  x=$(( $x + 1 ))
done
```