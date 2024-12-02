# Diagramas do Sistema

## Introdução
Os diagramas abaixo detalham a arquitetura, o fluxo de funcionamento e as relações internas e externas do ZLO Login. Esses diagramas foram criados para facilitar o entendimento de como o microserviço opera e como ele se integra à plataforma ZLO.

---

## 1. Diagrama de Arquitetura
Este diagrama representa a visão geral da arquitetura do Frontend utilizado pelo terceiro, onde ele escaneia a pulseira e acessa o frontend que está hospedado na AWS.

![diagrama c4-Arquitetura-Frontend drawio](https://github.com/user-attachments/assets/c1cf739d-40df-4c29-a2a4-92c637e58d33)


---

## 2. Diagrama de entidades do Banco de dados:
Este diagrama representa a visão geral de entidades pertinentes a aplicação do frontend que é utilizado pelo terceiro.

![image](https://github.com/user-attachments/assets/970e1d8a-83d5-4778-b8fc-343767e90c8a)

---

## 3. Diagrama de Entidades Relacionadas - Visão Geral

### 3.1 Diagrama do Microserviço de Autenticação
Deste diagrama, é feito a utilização do token temporário para que o Terceiro que está prestando ajuda ao escanear a pulseira do dependente, utiliza para conseguir acessar certos endpoints para garantir a segurança e não haver conflitos de informações.

![visao_geral](https://github.com/user-attachments/assets/1b247c69-3e6e-42bd-866d-321efc53cc7d)

### 3.2 Diagrama do sistema de notificação

![INotificationStorageService](https://github.com/user-attachments/assets/49960af5-cbee-4187-9b46-2cece1610500)

### 3.3 Diagrama do sistema de histórico de scans

![Scanhistory](https://github.com/user-attachments/assets/cd1d1355-2cf4-4c6d-b07e-64f53080c482)

### 3.4 Diagrama do sistema de armazenamento de dispositivos

![devicestorage](https://github.com/user-attachments/assets/abf26ce5-1f4f-4b2f-bc63-8d96beeffe13)


---

## 4. Fluxo de navegação

![diagrama c4-Fluxo do frontend drawio](https://github.com/user-attachments/assets/0d2c4603-9114-459c-a23a-85df2d1f3447)
