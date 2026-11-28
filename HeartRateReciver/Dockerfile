FROM alpine:latest

RUN apk add --no-cache python3 py3-pip

WORKDIR /app

COPY ./src/ ./

RUN pip install --no-cache-dir --break-system-packages -r requirements.txt

EXPOSE 9025

CMD ["python3", "main.py"]