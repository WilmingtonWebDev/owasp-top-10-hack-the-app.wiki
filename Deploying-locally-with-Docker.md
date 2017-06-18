If you already have docker installed the quickest way to get the Juice Shop App up and running is simply to run

```
docker run -d -p 3000:3000 bkimminich/juice-shop
```

Then navigate to http://localhost:3000

Alternatively if you want to run the App on port `80` run:

```
sudo docker run -d -p 80:3000 bkimminich/juice-shop
```

Then navigate to http://localhost