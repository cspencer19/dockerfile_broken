Commands: 

docker build -t broken-demo .

docker run --rm broken-demo

docker run --rm -it --entrypoint /bin/sh broken-demo

ls -la /app
cat /app/start.sh
sh -x /app/start.sh

echo "debug config" > /app/config.txt
/app/start.sh
