# 🚀 Meu Projeto DevOps

![CI Pipeline](https://github.com/jorgeluis-dev/meu-projeto-devops/actions/workflows/ci.yml/badge.svg)

Projeto prático desenvolvido durante o bootcamp **DevOps 360°: Da Linha de Comando à Automação** (Bootcamp DevOps 2026), promovido pelo **Instituto Matera**.

O objetivo do repositório é consolidar o ciclo completo de entrega contínua: automação em Linux/Shell Script, conteinerização com Docker, orquestração de serviços com Docker Compose e validação automatizada via pipeline de CI no GitHub Actions.

---

## 🛠️ Stack & Ferramentas
* **Sistema Operacional & Automação:** Linux (Ubuntu Server) & Bash / Shell Script
* **Versionamento:** Git & GitHub
* **Conteinerização:** Docker & Docker Compose
* **CI/CD:** GitHub Actions

---

## 📂 Estrutura do Repositório

```text
meu-projeto-devops/
├── .github/
│   └── workflows/       # Pipeline de CI (build e testes automatizados a cada push)
├── scripts/             # Scripts Bash de health check e etapas da esteira (build, test, deploy)
├── Dockerfile           # Definição da imagem da aplicação
└── compose.yaml         # Orquestração da aplicação integrada com Redis
```

---

## ▶️ Como Executar Localmente

### 1. Subindo os containers com Docker Compose
Certifique-se de ter o **Docker** e o **Docker Compose** instalados na máquina:

```bash
# Clonar o repositório
git clone [https://github.com/jorgeluis-dev/meu-projeto-devops.git](https://github.com/jorgeluis-dev/meu-projeto-devops.git)
cd meu-projeto-devops

# Construir e subir a aplicação + Redis em background
docker compose up -d --build
```

### 2. Verificando o status e os logs
```bash
# Listar containers ativos
docker compose ps

# Acompanhar os logs da aplicação
docker compose logs -f
```

### 3. Executando os scripts de automação
```bash
# Dar permissão de execução (caso necessário)
chmod +x scripts/*.sh

# Rodar o health check
./scripts/healthcheck.sh
```

### 4. Encerrando o ambiente
```bash
docker compose down
```

---

## ⚙️ Integração Contínua (CI)
A cada `push` ou `pull request` na branch principal, o **GitHub Actions** executa automaticamente:
1. Validação sintática dos scripts Shell.
2. Build da imagem Docker.
3. Execução dos testes automatizados da aplicação.

---

## 🏅 Certificação
* **Curso:** DevOps 360°: Da Linha de Comando à Automação (20 horas)
* **Instituição:** Instituto Matera (Novembro/2026)
* **Autor:** [Jorge Luis Oliveira](https://www.linkedin.com/in/jorgeluissampaiodeoliveira)
