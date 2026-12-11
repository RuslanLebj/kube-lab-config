# Учебная конфигурация Kubernetes

Пример показывает, как два манифеста для HTTP-сервера на Python становятся Helm-чартом и получают настройки для отдельного окружения.

- [Chart.yaml](charts/python-demo/Chart.yaml) — имя и версия чарта. `apiVersion: v2` относится к формату чарта Helm.
- [templates](charts/python-demo/templates) — шаблоны Kubernetes Deployment и Service.
- [values.yaml чарта](charts/python-demo/values.yaml) — значения по умолчанию: образ, число реплик и порты.
- [values.yaml окружения development](development/python-demo/values.yaml) — значения, которые переопределяют настройки чарта. Например, изменение `replicas: 1` на `replicas: 2` меняет число Pod в итоговом Deployment.

Из корня репозитория проверь чарт и посмотри, какой YAML он генерирует:

```bash
helm lint charts/python-demo -f development/python-demo/values.yaml
helm template python-demo charts/python-demo -n default -f development/python-demo/values.yaml
```

`python-demo` после `helm template` — имя релиза. Шаблоны используют его как имя Deployment и Service и как значение метки `app`. Оба вызова работают локально, без деплоя.
