# 多平台基础镜像 - 支持 ARM 和 X86
FROM nginx:1.25-alpine

# 设置工作目录
WORKDIR /usr/share/nginx/html

# 删除默认的nginx页面
RUN rm -rf ./*

# 复制单文件应用（Three.js 与 OrbitControls 已内联）
COPY index.html .

# 配置nginx
RUN echo 'server { \
    listen 80; \
    server_name localhost; \
    root /usr/share/nginx/html; \
    index index.html; \
    location / { \
        try_files $uri $uri/ /index.html; \
    } \
    gzip on; \
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml; \
}' > /etc/nginx/conf.d/default.conf

# 暴露端口
EXPOSE 80

# 启动nginx
CMD ["nginx", "-g", "daemon off;"]
