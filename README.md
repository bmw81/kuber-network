# Домашнее задание к занятию "`Сетевое взаимодействие в K8S. Часть 1`" - `Белов Михаил`

### Цель задания

В тестовой среде Kubernetes необходимо обеспечить доступ к приложению, установленному в предыдущем ДЗ и состоящему из двух контейнеров, по разным портам в разные контейнеры как внутри кластера, так и снаружи.

---

### Чеклист готовности к домашнему заданию

1. Установленное k8s-решение (например, MicroK8S).

![Microk8s version](./img/mk8s_vers.png)

2. Установленный локальный kubectl.

![Kubectl version](./img/kctl_vrs.png)

3. Редактор YAML-файлов с подключенным Git-репозиторием.

![VSC version](./img/vsc_vrs.png)

---

### Инструменты и дополнительные материалы, которые пригодятся для выполнения задания

1. Описание [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) и примеры манифестов.
2. Описание [Service](https://kubernetes.io/docs/concepts/services-networking/service/).
3. Описание [Multitool](https://github.com/wbitt/Network-MultiTool).
4. Описание [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/).

---

### Задание 1. Создать Deployment и обеспечить доступ к контейнерам приложения по разным портам из другого Pod внутри кластера

1. Создать [Deployment приложения](apps_set.yml), состоящего из двух контейнеров (nginx и multitool), с количеством реплик 3 шт.
2. Создать [Service](deploy_svc.yml), который обеспечит доступ внутри кластера до контейнеров приложения из п.1 по порту 9001 — nginx 80, по 9002 — multitool 8080.
3. Создать [отдельный Pod с приложением multitool](multitool.yml) и убедиться с помощью curl, что из пода есть доступ до приложения из п.1 по разным портам в разные контейнеры.
- Поднять все поды и сервис:
```
k apply -f apps_set.yml
k apply -f deploy_svc.yml
k apply -f multitool.yml
```
- Проверить статус:
```
k get pods
k get svc
```
![Pods Up](./img/pods_up.png)
![Svc Up](./img/svc_up.png)
- Зайти в контейнер multitool:
```
k exec -it multitool -- bash
```
- Проверить доступность сервисов:
```
curl netology-svc:9001
curl netology-svc:9002
```
![Curl services](./img/curl_svcs.png)

4. Продемонстрировать доступ с помощью curl по доменному имени сервиса.
5. Предоставить манифесты Deployment и Service в решении, а также скриншоты или вывод команды п.4.

---

### Задание 2. Создать Service и обеспечить доступ к приложениям снаружи кластера

1. Создать [отдельный Service](node_svc.yml) приложения из Задания 1 с возможностью доступа снаружи кластера к nginx, используя тип NodePort.
2. Продемонстрировать доступ с помощью браузера или curl с локального компьютера.
- Узнать порт для подключения можно из манифеста или:
```
k get svc nginx-svc
```
- Узнать IP-адрес ноды:
```
kubectl get nodes -o wide
```
- Проверка доступности сервиса (Nginx):
```
curl 192.168.0.114:30080
```
![Curl NodePort](./img/curl_ndprt.png)

3. Предоставить манифест и Service в решении, а также скриншоты или вывод команды п.2.

---

### Задание 3: Настройка Ingress

#### Задача

Развернуть два приложения (`frontend` и `backend`) и обеспечить доступ к ним через Ingress по разным путям.

#### Шаги выполнения

1. **Развернуть два Deployment:**
- [`frontend` (образ `nginx`)](./frontend.yml).
- [`backend` (образ `wbitt/network-multitool`)](./backend.yml).
```
k apply -f frontend.yml
k apply -f backend.yml
k get pods
```
![Frontend & Backend status](./img/front_back_sts.png)

2. **Создать Service** для каждого приложения.

[Сервис для frontend](frontend_svc.yml)

[Сервис для backend](backend_svc.yml)

3. **Включить Ingress-контроллер:**
```
 microk8s enable ingress
```

4. **Создать Ingress**, который:
- Открывает `frontend` по пути `/`.
- Открывает `backend` по пути `/api`.

[Файл Ingress](ingress.yml)
[Файл middleware для удаления префикса в Traefic](middleware.yml)

- Запуск служб:
```
k apply -f frontend.yml
k apply -f backend.yml
k apply -f frontend_svc.yml
k apply -f backend_svc.yml
k apply -f middleware.yml
k apply -f ingress.yml
k get pods
k get svc
k get ingress
```
- Тестирование доступности сервисов:
```
curl http://localhost/
```
![Ingress frontend](./img/ingrs_frtnd.png)
```
curl http://localhost/api
```
![Ingress backend](./img/ingrs_bcknd.png)