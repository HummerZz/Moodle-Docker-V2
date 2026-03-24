FROM moodlehq/moodle-php-apache:8.2-bookworm

USER root

RUN apt-get update \
    && apt-get install -y git \
    && rm -rf /var/lib/apt/lists/*

RUN git clone --depth 1 --branch MOODLE_501_STABLE https://github.com/moodle/moodle.git /srv/moodle \
    && mkdir -p /srv/moodledata \
    && chown -R www-data:www-data /srv/moodle /srv/moodledata

ENV APACHE_DOCUMENT_ROOT=/srv/moodle/public

EXPOSE 80