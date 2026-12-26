FROM python:3.14-alpine AS runner

LABEL author="Ryan Draga <ryan.draga@boxingoctop.us>"
LABEL version="3.0"

ENV PYTHONDONTWRITEBYTECODE 1

RUN apk update && apk upgrade
RUN adduser -D ci2
RUN mkdir /app
RUN chown ci2:ci2 /app

COPY . /app
WORKDIR /app
RUN pip install -r requirements.txt --no-cache-dir --disable-pip-version-check \
    && pip uninstall -y pip

USER ci2

ENTRYPOINT [ "gunicorn", "app:app", "-c", "gunicorn.conf.py" ]
