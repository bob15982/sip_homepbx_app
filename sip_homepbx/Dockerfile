ARG BUILD_FROM=ghcr.io/home-assistant/base:latest
FROM ${BUILD_FROM}

RUN apk add --no-cache asterisk asterisk-srtp asterisk-opus asterisk-sounds-en openssl gettext-envsubst

COPY rootfs /

RUN chmod a+x /etc/services.d/asterisk/run \
    && touch /etc/asterisk/confbridge.conf /etc/asterisk/res_parking.conf /etc/asterisk/pjsip_notify.conf
