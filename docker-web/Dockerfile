# Usar la imagen oficial de Nginx como base
FROM nginx

# Copiar la configuración personalizada de Nginx al contenedor
COPY default.conf /etc/nginx/conf.d/default.conf
RUN mkdir -p /var/cache/nginx && \
    chown -R nginx:nginx /var/cache/nginx

# Copiar la página web al contenedor
COPY index.html /usr/share/nginx/html/index.html

# Cambiar al usuario no privilegiado para mayor seguridad

