# base leve
FROM nginx:stable-alpine

# remover arquivos default (limpeza)
RUN rm -rf /usr/share/nginx/html/*

# copiar site estático
COPY static/ /usr/share/nginx/html/

# exposição interna (no container, nginx usa 80)
EXPOSE 80

# otimização: evitar layer desnecessário
CMD ["nginx", "-g", "daemon off;"]
