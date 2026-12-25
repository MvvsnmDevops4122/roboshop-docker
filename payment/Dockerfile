FROM python:3.14

WORKDIR /app
EXPOSE 8080

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY *.py .

CMD ["gunicorn", "--config", "gunicorn.conf.py", "--no-control-socket", "payment:app"]