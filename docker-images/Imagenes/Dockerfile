FROM mikeldalmauc/nginx:1.0

WORKDIR /usr/share/nginx/html

# Añade tu fragmento al final del index.html del alumno anterior
COPY add.html add.html
COPY images.jpg images.jpg
RUN cat add.html >> index.html && rm add.html

