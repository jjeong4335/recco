FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    FLASK_APP=recco

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000
# On every start, ensure an admin account exists (create it if missing), then run the dev server
CMD ["sh", "-c", "flask ensure-admin && exec flask run --host=0.0.0.0 --port=5000 --debug"]
