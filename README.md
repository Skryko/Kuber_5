
Задание 1. Работа с ConfigMap

Цель

Развернуть приложение из двух контейнеров:

* nginx;
* multitool.

Веб-страница для nginx должна подключаться через ConfigMap.

⸻

Манифест ConfigMap

Файл: configmap-web.yaml

apiVersion: v1
kind: ConfigMap
metadata:
  name: web-content
  namespace: default
data:
  index.html: |
    <!DOCTYPE html>
    <html>
    <head>
      <meta charset="UTF-8">
      <title>ConfigMap Kubernetes</title>
    </head>
    <body>
      <h1>Привет от Kubernetes!</h1>
      <p>Эта страница подключена в nginx через ConfigMap.</p>
    </body>
    </html>

ConfigMap содержит файл index.html, который далее подключается внутрь контейнера nginx.

⸻

Манифест Deployment

Файл: deployment.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
          volumeMounts:
            - name: web-content-volume
              mountPath: /usr/share/nginx/html
        - name: multitool
          image: wbitt/network-multitool
          env:
            - name: HTTP_PORT
              value: "8080"
          ports:
            - containerPort: 8080
      volumes:
        - name: web-content-volume
          configMap:
            name: web-content

В Deployment используется два контейнера в одном Pod:

* nginx — отдаёт HTML-страницу;
* multitool — используется для проверки доступности страницы через curl.

Файл index.html из ConfigMap монтируется в директорию:

/usr/share/nginx/html

⸻

Применение манифестов

kubectl apply -f configmap-web.yaml
kubectl apply -f deployment.yaml

⸻

Проверка работы

Проверка созданного ConfigMap:

kubectl get configmap web-content

Проверка Pod:

kubectl get pods

Проверка доступности страницы из контейнера multitool:

kubectl exec -it deploy/web-app -c multitool -- curl http://localhost

Ожидаемый результат — вывод HTML-страницы:

<h1>Привет от Kubernetes!</h1>
<p>Эта страница подключена в nginx через ConfigMap.</p>

Место для скриншота задания 1:

Вставить скриншот: вывод kubectl get pods и kubectl exec -it deploy/web-app -c multitool -- curl http://localhost

⸻

Задание 2. Настройка HTTPS с Secrets

Цель

Настроить HTTPS-доступ к приложению с использованием самоподписанного TLS-сертификата, Kubernetes Secret и Ingress.

⸻

Включение Ingress в Minikube

Перед настройкой Ingress была выполнена проверка состояния addon:

minikube addons list | grep ingress

Если Ingress был выключен, он включался командой:

minikube addons enable ingress

Проверка Pod ingress-контроллера:

kubectl get pods -n ingress-nginx

⸻

Генерация TLS-сертификата

Для HTTPS был создан самоподписанный сертификат:

openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout tls.key -out tls.crt -subj "/CN=myapp.example.com"

В результате были получены файлы:

tls.crt
tls.key

⸻

Создание Secret

Secret был создан командой:

kubectl create secret tls tls-secret --cert=tls.crt --key=tls.key

После этого Secret был сохранён в YAML-файл:

kubectl get secret tls-secret -o yaml > secret-tls.yaml

⸻

Манифест Secret

Файл: secret-tls.yaml

apiVersion: v1
kind: Secret
metadata:
  name: tls-secret
  namespace: default
type: kubernetes.io/tls
data:
  tls.crt: <base64-значение сертификата>
  tls.key: <base64-значение приватного ключа>

В репозитории приватные ключи отдельно не публикуются. Для защиты от случайной загрузки ключей используется .gitignore.

⸻

Манифест Service

Файл: service.yaml

apiVersion: v1
kind: Service
metadata:
  name: web-app-service
  namespace: default
spec:
  type: ClusterIP
  selector:
    app: web-app
  ports:
    - name: http
      port: 80
      targetPort: 80

Service нужен для того, чтобы Ingress мог направлять трафик на приложение.

⸻

Манифест Ingress

Файл: ingress-tls.yaml

apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-app-ingress
  namespace: default
spec:
  tls:
    - hosts:
        - myapp.example.com
      secretName: tls-secret
  rules:
    - host: myapp.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-app-service
                port:
                  number: 80

Ingress настроен на доменное имя:

myapp.example.com

Для TLS используется Secret:

tls-secret

⸻

Применение манифестов

kubectl apply -f service.yaml
kubectl apply -f ingress-tls.yaml

⸻

Проверка HTTPS-доступа

Проверка Secret:

kubectl get secret tls-secret

Проверка Service:

kubectl get svc

Проверка Ingress:

kubectl get ingress

Проверка HTTPS через curl -k:

curl -k --resolve myapp.example.com:443:$(minikube ip) https://myapp.example.com

Параметр -k используется, потому что сертификат самоподписанный.

Ожидаемый результат — вывод HTML-страницы из ConfigMap:

<h1>Привет от Kubernetes!</h1>
<p>Эта страница подключена в nginx через ConfigMap.</p>

Место для скриншота задания 2:

Вставить скриншот: вывод kubectl get secret tls-secret, kubectl get ingress и curl -k --resolve myapp.example.com:443:$(minikube ip) https://myapp.example.com

⸻

Задание 3. Настройка RBAC

Цель

Создать пользователя developer с ограниченными правами.

Пользователь должен иметь возможность:

* смотреть список Pod;
* смотреть описание Pod;
* смотреть логи Pod.

При этом пользователь не должен иметь лишних прав, например на просмотр Deployment или создание ресурсов.

⸻

Генерация сертификата пользователя

Создание приватного ключа:

openssl genrsa -out developer.key 2048

Создание CSR-запроса:

openssl req -new -key developer.key -out developer.csr -subj "/CN=developer"

Подписание сертификата через CA Minikube:

openssl x509 -req -in developer.csr -CA ~/.minikube/ca.crt -CAkey ~/.minikube/ca.key -CAcreateserial -out developer.crt -days 365

Проверка созданных файлов:

ls -l developer.key developer.csr developer.crt

⸻

Манифест Role

Файл: role-pod-reader.yaml

apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: default
rules:
  - apiGroups: [""]
    resources:
      - pods
      - pods/log
    verbs:
      - get
      - list
      - watch

Эта Role даёт доступ только к Pod и логам Pod в namespace default.

В Kubernetes RBAC нет отдельного verb describe. Команда kubectl describe pod использует права get на Pod и связанные данные.

⸻

Манифест RoleBinding

Файл: rolebinding-developer.yaml

apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developer-pod-reader-binding
  namespace: default
subjects:
  - kind: User
    name: developer
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io

RoleBinding связывает пользователя developer с ролью pod-reader.

⸻

Применение RBAC-манифестов

kubectl apply -f role-pod-reader.yaml
kubectl apply -f rolebinding-developer.yaml

Проверка созданных Role и RoleBinding:

kubectl get role,rolebinding

⸻

Добавление пользователя в kubeconfig

kubectl config set-credentials developer --client-certificate=developer.crt --client-key=developer.key
kubectl config set-context developer-context --cluster=minikube --namespace=default --user=developer

⸻

Проверка прав пользователя

Проверка доступа к Pod:

kubectl auth can-i get pods --as=developer

Ожидаемый результат:

yes

Проверка доступа к логам Pod:

kubectl auth can-i get pods/log --as=developer

Ожидаемый результат:

yes

Проверка отсутствия доступа к Deployment:

kubectl auth can-i get deployments --as=developer

Ожидаемый результат:

no

Проверка просмотра Pod:

kubectl get pods --as=developer

Проверка просмотра логов Pod:

kubectl logs $(kubectl get pod -l app=web-app -o jsonpath='{.items[0].metadata.name}') -c nginx --as=developer

Для проверки была также выполнена команда:

kubectl logs deploy/web-app -c nginx --as=developer

Она вернула ошибку доступа к Deployment:

Error from server (Forbidden): deployments.apps "web-app" is forbidden: User "developer" cannot get resource "deployments" in API group "apps" in the namespace "default"

Это ожидаемое поведение, потому что пользователю developer выданы права только на pods и pods/log, но не на deployments.

Место для скриншота задания 3:

Вставить скриншот: вывод kubectl get role,rolebinding
Вставить скриншот: вывод kubectl auth can-i get pods --as=developer, kubectl auth can-i get pods/log --as=developer и kubectl auth can-i get deployments --as=developer
Вставить скриншот: вывод kubectl get pods --as=developer
Вставить скриншот: вывод kubectl logs <имя-pod> -c nginx --as=developer

⸻

Файл .gitignore

Чтобы случайно не загрузить приватные ключи и сертификаты в GitHub, был добавлен файл .gitignore.

Файл: .gitignore

*.key
*.crt
*.csr
*.srl

⸻

Итоговая структура файлов

В репозиторий добавлены основные манифесты:

README.md
configmap-web.yaml
deployment.yaml
service.yaml
secret-tls.yaml
ingress-tls.yaml
role-pod-reader.yaml
rolebinding-developer.yaml
.gitignore

Файлы приватных ключей и сертификатов не загружаются в репозиторий:

tls.key
developer.key
developer.csr
developer.crt
tls.crt

⸻

Вывод

В ходе работы были настроены основные механизмы Kubernetes для управления конфигурацией и доступом:

* через ConfigMap была подключена HTML-страница в nginx;
* через Secret и Ingress был настроен HTTPS-доступ к приложению;
* через RBAC был создан пользователь developer с ограниченными правами на просмотр Pod и логов.

Все задания выполнены, манифесты подготовлены, доступность приложения и права пользователя проверены командами kubectl и curl.
