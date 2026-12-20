FROM python:3.11@sha256:451ded09f0f625f8e484ce55d0652460361878e613687bd20609d83e1f3d888e

WORKDIR /app
COPY requirements.txt ./
COPY src/ ./src

RUN pip install -r requirements.txt

COPY quotes.txt ./quotes.txt
COPY quotes.txt ./src/quotes.txt
COPY start.sh ./

EXPOSE 8002

CMD ["./start.sh"]
