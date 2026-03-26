### Example 1

## Use the image for first stage
FROM python:3.12.8 AS builder

WORKDIR /app

## Copy requirements.txt file in the /app directory
COPY requirements.txt .

## Mehod 1 for packages setup start
# RUN python -m venv /opt/packages
# ENV PATH="/opt/packages/bin:$PATH"
# RUN pip install --no-cache-dir -r requirements.txt
## Mehod 1 for packages setup end

## Mehod 2 for packages setup start
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt
## Mehod 2 for packages setup end

## Use the image for secend stage
FROM python:3.12-slim

WORKDIR /app

## Mehod 1 for packages setup start
# ENV PATH="/opt/packages/bin:$PATH"
# COPY --from=builder /opt/packages /opt/packages
## Mehod 1 for packages setup end

## Mehod 2 for packages setup start
COPY --from=builder /install /usr/local
## Mehod 2 for packages setup end

COPY . .

EXPOSE 5000

CMD [ "python", "app.py" ]