# Serve with Nginx + HTTPS
FROM nginx:alpine

# Copiar archivos ya construidos
COPY dist /usr/share/nginx/html

# Copiar certificados SSL
COPY certs/selfsigned.crt /etc/ssl/certs/selfsigned.crt
COPY certs/selfsigned.key /etc/ssl/private/selfsigned.key

# Copiar configuración de Nginx
COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 443
CMD ["nginx", "-g", "daemon off;"]
