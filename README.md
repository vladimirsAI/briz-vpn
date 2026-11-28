# Бриз VPN

VPN на собственном сервере WireGuard. Доступ по приглашениям, без подписок. Windows, Android и iOS используют один API выдачи профилей. Закрытый ключ клиента остаётся на устройстве.

## Исходный код

[briz-vpn.bundle](briz-vpn.bundle) содержит ветку `main`, историю коммитов и все исходники. Клонируйте её двумя командами.

```bash
git clone https://github.com/vladimirsAI/briz-vpn.git briz-vpn-download
git clone --branch main briz-vpn-download/briz-vpn.bundle briz-vpn
cd briz-vpn
```

В распакованном репозитории `README.md` описывает развёртывание и сборку клиентов. Там же доступны `compose.yaml`, спецификация API, политика приватности, тесты и лицензия MIT.

## Запуск на своём узле

Нужен Linux-сервер с Docker Compose v2, публичным IPv4 и DNS-именем. Откройте TCP 80/443 и UDP 51820, затем задайте параметры узла в `.env`.

```bash
sudo modprobe wireguard
cp .env.example .env
nano .env
sudo docker compose up -d --build --wait
sudo docker compose exec -T vpn python -m briz.admin invite "Моё устройство" --hours 24
```

Введите HTTPS-адрес и полученный код в клиенте. Статус «Подключено» появляется после рукопожатия WireGuard.

Результаты сборки и серверных тестов отображаются во вкладке [Actions](https://github.com/vladimirsAI/briz-vpn/actions).
