# 🩸 API Simples – Hemocentro
 
API REST desenvolvida em **Python (Flask)** para gerenciar dados básicos de um hemocentro: **doadores**, **bolsas de sangue** e **login de usuários**.
 
Projeto criado para aprendizado durante as aulas na PUCPR, com foco em construir rotas HTTP, validar dados de entrada e persistir informações.
 
## ✨ Funcionalidades
 
- Cadastro, listagem, busca e remoção de **doadores**
- Cadastro, listagem, busca e atualização de **bolsas de sangue**
- Busca de doadores e bolsas por **tipo sanguíneo**
- **Login** de usuários com validação de campos
- Validação de campos obrigatórios e de tipos (string, inteiro, float)
- **CORS** habilitado para consumo por um front-end (ex.: Angular)
 
## 🛠️ Tecnologias
 
- Python 3
- Flask
- Flask-CORS
- Arquivos JSON para armazenamento dos dados
 
## ▶️ Como rodar
 
```bash
# 1. Clone o repositório
git clone https://github.com/Maicon-Quevedo/api-simples-hemocentro.git
cd api-simples-hemocentro
 
# 2. (Opcional) Crie e ative um ambiente virtual
python -m venv venv
source venv/bin/activate      # Linux/Mac
venv\Scripts\activate         # Windows
 
# 3. Instale as dependências
pip install -r requirements.txt
 
# 4. Inicie a API
python rotas.py
```
 
A API sobe em `http://127.0.0.1:5000`.
 
## 📡 Endpoints
 
### Doadores
 
| Método | Rota | Descrição |
|---|---|---|
| GET | `/doadores` | Lista todos os doadores |
| GET | `/doadores/<tipo_sanguineo>` | Lista doadores por tipo sanguíneo (ex.: `/doadores/O+`) |
| GET | `/doadores/id/<id>` | Busca um doador pelo id |
| GET | `/doadores/cpf/<cpf>` | Busca um doador pelo CPF |
| POST | `/doadores` | Cadastra um novo doador |
| DELETE | `/doadores/id/<id>` | Remove um doador pelo id |
 
### Bolsas de sangue
 
| Método | Rota | Descrição |
|---|---|---|
| GET | `/bolsas` | Lista as bolsas (tipo, quantidade, volume, local, temperatura e status) |
| GET | `/bolsas/<tipo>` | Retorna a primeira bolsa encontrada do tipo sanguíneo informado (ex.: `/bolsas/AB-`) |
| GET | `/bolsas/id/<id>` | Busca uma bolsa pelo id |
| POST | `/bolsas` | Cadastra uma nova bolsa |
| PUT | `/bolsas/<id>` | Atualiza os dados de uma bolsa |
 
### Autenticação
 
| Método | Rota | Descrição |
|---|---|---|
| POST | `/login` | Valida e-mail e senha de um usuário |
 
## 📥 Exemplos de uso
 
**Cadastrar um doador**
 
```bash
curl -X POST http://127.0.0.1:5000/doadores \
  -H "Content-Type: application/json" \
  -d '{
    "id": 10,
    "nome": "Fulano de Tal",
    "cpf": "00000000000",
    "idade": 25,
    "peso": 72.5,
    "altura": 1.75,
    "genero": "Masculino",
    "tipo_sanguineo": "O+",
    "cidade": "Toledo",
    "telefone": "45900000000"
  }'
```
 
Resposta (`201`):
 
```json
{ "mensagem": "doador cadastrado com sucesso!" }
```
 
**Cadastrar uma bolsa de sangue**
 
```bash
curl -X POST http://127.0.0.1:5000/bolsas \
  -H "Content-Type: application/json" \
  -d '{
    "id": 20,
    "tipo_sanguineo": "A+",
    "quantidade": 5,
    "volume_ml": 450,
    "volume_total_ml": 2250,
    "local_armazenamento": "Hospital Exemplo",
    "status": "disponivel",
    "temperatura": 2
  }'
```
 
## 🗂️ Estrutura do projeto
 
```
api-simples-hemocentro/
├── rotas.py              # Aplicação Flask e todas as rotas
├── doadores.json         # Dados de exemplo dos doadores
├── bolsas_sangues.json   # Dados de exemplo das bolsas de sangue
├── usuarios.json         # Dados de exemplo dos usuários (login)
├── requirements.txt
└── README.md
```
 
## 👤 Autor
 
**Maicon Quevedo** · [GitHub](https://github.com/Maicon-Quevedo)
 