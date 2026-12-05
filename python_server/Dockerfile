FROM python:3.11@sha256:9392c19067a0fc7e64ba20f7f35edf14a9002ede2a2b23e121bdba49e3252601

WORKDIR /app
COPY requirements.txt ./
COPY src/ ./src

RUN pip install -r requirements.txt

COPY quotes.txt ./quotes.txt
COPY quotes.txt ./src/quotes.txt
COPY start.sh ./

EXPOSE 8002

CMD ["./start.sh"]
