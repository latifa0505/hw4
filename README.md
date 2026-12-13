# Домашнее задание №4: Облака

**ФИО:** Тимерханова Латифа Рустемовна
**Ожидаемое количество баллов:** 8
**Terraform-бонусы:** 0 (инфраструктура развернута вручную через веб-интерфейс Yandex Cloud)

## Уровень 4: Регистрация
Аккаунт создан, вход в консоль выполнен. <img width="1440" height="900" alt="Снимок экрана 2026-12-13 в 15 17 34" src="https://github.com/user-attachments/assets/115c4c7a-b5f0-499a-9ccc-49a2909e9ec8" />


## Уровень 6: Сеть, подсеть и работающая ВМ
- Создана сеть `hw4` и подсеть `hw4-ru-central1-a`.<img width="1440" height="900" alt="Снимок экрана 2026-12-13 в 15 18 46" src="https://github.com/user-attachments/assets/b2b8e5ad-5fb4-4121-a001-70689c0af7e1" />
<img width="1440" height="900" alt="Снимок экрана 2026-12-13 в 15 18 43" src="https://github.com/user-attachments/assets/c3a93514-4bc7-40a8-b01e-308161697a90" />

- Создана Linux ВМ. Внутренний IP: 10.128.0.3, внешний IP: 89.169.153.173.<img width="1440" height="900" alt="Снимок экрана 2026-12-13 в 15 18 52" src="https://github.com/user-attachments/assets/cf6c981a-d368-46b4-944c-6e6c9df97136" />
<img width="1440" height="900" alt="Снимок экрана 2026-12-13 в 15 22 41" src="https://github.com/user-attachments/assets/f6fe3495-ad19-4c00-9ed1-9aa142a06459" />

Имя хоста: compute-vm-2-2-10-ssd-1797147011117
Внутренний IP ВМ: 10.128.0.3
Внешний IP ВМ: 89.169.153.173
Диапазон подсети: 10.128.0.0/24 

## Уровень 8: Балансировщик и две ВМ
- Развернуты две ВМ с Docker-контейнерами (SSD и HDD).
  <img width="1440" height="900" alt="Снимок экрана 2026-12-13 в 15 31 47" src="https://github.com/user-attachments/assets/d3025362-a8c7-47ae-a2bd-b2e58530ddb7" />

- Настроен L7-балансировщик с проверками состояния (Health checks).
- Прямой доступ к ВМ закрыт (порт 80 разрешен только для балансировщика).
  <img width="1440" height="900" alt="Снимок экрана 2026-12-13 в 15 31 47" src="https://github.com/user-attachments/assets/d4b0d8c2-0cae-4830-9fbc-3f5a40e1bc34" />
<img width="1440" height="900" alt="Снимок экрана 2026-12-13 в 15 31 42" src="https://github.com/user-attachments/assets/ded2b377-6f5a-46f9-bdc4-8b2058f4f0fe" />
<img width="1440" height="900" alt="Снимок экрана 2026-12-13 в 15 31 31" src="https://github.com/user-attachments/assets/b91df53b-1998-4338-9e14-ccaf47778a19" />
<img width="1440" height="900" alt="Снимок экрана 2026-12-13 в 15 31 26" src="https://github.com/user-attachments/assets/3c3c5322-def7-4c79-aaa3-a8823b6b65fe" />


### Доказательства проверок:
**1. Балансировщик доступен извне (проверка через check-host.net):**<img width="1440" height="900" alt="Снимок экрана 2026-12-13 в 15 33 47" src="https://github.com/user-attachments/assets/2b5c826b-f723-428c-8893-b94e09fc8672" />

**2. Чередование ответов от двух ВМ:**<img width="1440" height="900" alt="Снимок экрана 2026-12-13 в 15 33 47" src="https://github.com/user-attachments/assets/fd5711eb-2169-4dda-9ee5-f0ba31521cf3" />


**3. Проверка отказоустойчивости (остановка одной ВМ):**<img width="1440" height="900" alt="Снимок экрана 2026-12-13 в 15 35 57" src="https://github.com/user-attachments/assets/881b4b70-eaba-4d1b-bdc3-15098e16b356" />


**4. Прямой доступ к ВМ закрыт:**<img width="1440" height="900" alt="Снимок экрана 2026-12-13 в 15 37 52" src="https://github.com/user-attachments/assets/b1d32c89-070d-4eae-ae9f-5a0d67b4f221" />

