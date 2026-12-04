FROM python:3.12-slim

WORKDIR /usr/src/app

# Install Python dependencies
COPY Auction_site/requirements.txt .
RUN pip install --upgrade pip && pip install --no-cache-dir -r requirements.txt

# Copy project code into container
COPY Auction_site/ .

EXPOSE 8000

CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]

