## Deployment Instructions

#### Online
http://jacobwilkins.pythonanywhere.com/home
#### Localhost
1. Install Flask:
```pip install flask```
2. Run Movifier:
```sudo python main.py```
   Wait for the dataset to index movies. This will take a while unless you change the number of movies indexed to a lower number. The default is 1000. You can change this in main.py. Afterward, you will see a message ``` * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)``` in the terminal.
3. In a browser (localhost, port 5000):
```http://127.0.0.1:5000/```