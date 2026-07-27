FROM python:3.12-slim

WORKDIR /app

# создаём непривилегированного пользователя
RUN adduser --disabled-password --gecos '' appuser

COPY app.py .

USER appuser

EXPOSE 8080

CMD ["python", "app.py"]
