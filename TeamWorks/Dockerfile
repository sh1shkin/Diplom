FROM python:3.11-slim

WORKDIR /app

# Копируем requirements.txt (если он в CRM_SYSTEM, или скорректируй путь)
COPY requirements.txt .

# Устанавливаем зависимости
RUN pip install --no-cache-dir -r requirements.txt

# Копируем весь проект (теперь . — это CRM_SYSTEM)
COPY . .

# Отладка: проверим файлы
RUN echo "=== Содержимое /app ===" && ls -la /app/ && echo "=== Конец ==="

# Проверяем manage.py
RUN if [ ! -f manage.py ]; then echo "ERROR: manage.py не найден!" && exit 1; fi

# Collectstatic (опционально)
RUN python manage.py collectstatic --noinput || true

EXPOSE 8000

CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]