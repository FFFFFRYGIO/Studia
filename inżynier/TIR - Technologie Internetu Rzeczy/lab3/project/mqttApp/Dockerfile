# Dockerfile.mqttApp
FROM python:3.15

WORKDIR /app

COPY requirements.txt /app/
RUN pip install --no-cache-dir -r requirements.txt

COPY . /app/

CMD ["python", "-u", "mqtt_app.py"]