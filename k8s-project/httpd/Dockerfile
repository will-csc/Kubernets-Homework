FROM httpd:2.4-alpine

# remover conteúdo default
RUN rm -rf /usr/local/apache2/htdocs/*

# copiar site
COPY www/ /usr/local/apache2/htdocs/

EXPOSE 80

CMD ["httpd-foreground"]
