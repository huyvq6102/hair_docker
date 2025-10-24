# packman-docker
年賀状パック管理システム『パックマン』の開発環境用リポジトリ

## 構築
### Docker
```
git clone https://github.com/futabadev/packman-docker.git
(SSHの場合)git clone ssh://git@github.com:futabadev/packman-docker.git
cd packman-docker
docker compose up -d --build
docker compose exec app chmod o+w /var/log/php
```
Dockerが起動したので、その中にアプリケーションを設置していきます。

www直下に設置するのでwwwに移動
```
cd www
```
### API (Laravel)
```
git clone https://github.com/futabadev/packman-api.git app
(SSHの場合)git clone ssh://git@github.com:futabadev/packman-api.git app
cd app
git checkout development
docker compose exec app bash
chmod o+w -R storage
chmod o+w bootstrap/cache
cp .env.local .env
composer install
php artisan migrate
php artisan db:seed
npm install
npm run build
exit
cd ..
```
### Front (Next.js)
```
git clone https://github.com/futabadev/packman-front.git front
(SSHの場合)git clone ssh://git@github.com:futabadev/packman-front.git front
cd front
git checkout development
docker compose exec front ash
yarn install
exit
cd ..
```
### Nodeの起動
```
docker compose exec front yarn dev
```
## サイトアクセス
http://packman.localhost:3000

## ログインユーザー登録
appコンテナに入り、tinkerで登録する

(登録情報は任意)
```
docker compose exec app bash
php artisan tinker
App\Models\User([
'name'=>'テスト',
'email'=>'test@example.com',
'password'=>Hash::make('0123654789'),
])->syncRoles(['administrator']);
exit
exit
```

## ツール
### phpMyAdmin
http://localhost:8080
### Swagger Editor
http://localhost:8081
### Swagger UI
http://localhost:8082
### Prisma
http://localhost:8083
### Mailpit
http://localhost:8025
