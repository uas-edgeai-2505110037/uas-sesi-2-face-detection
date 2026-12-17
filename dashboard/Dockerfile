FROM python:3.11-slim
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
RUN groupadd -g 10001 app && useradd -u 10001 -g app -s /usr/sbin/nologin -m app
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN chown -R app:app /app
ENV PORT=8000
USER app
EXPOSE 8000
HEALTHCHECK --interval=15s --timeout=5s --retries=3 --start-period=15s \
  CMD python -c "import urllib.request as u; u.urlopen('http://127.0.0.1:8000/health', timeout=3)" || exit 1
CMD ["gunicorn", "-b", "0.0.0.0:8000", "-w", "2", "--threads", "2", "-t", "120", "app:app"]