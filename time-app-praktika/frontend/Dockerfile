FROM node:alpine 
#создаем папку в контейнере
WORKDIR /time-app
#копируем все файлы с 
#зависимости вначале, чтобы ничего не сломалось
COPY package*.json ./
#выполняем установку
RUN npm install
#копируем остальные файлы
COPY . .
#порт ищем в других файликах
EXPOSE 8954

CMD ["npm", "run", "dev"]
