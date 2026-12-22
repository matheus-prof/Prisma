# 🔷 Projeto PRISMA — FuzzyLab

<p align="left">
  <img alt="FuzzyLab" src="https://img.shields.io/badge/FuzzyLab-111111?style=for-the-badge&labelColor=FFFFFF">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="Django" src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
</p>

O **Prisma** é um sistema web desenvolvido em **Python (Django)** com banco de dados **MySQL**, projetado para estruturar e otimizar o **processo seletivo de candidatos do FuzzyLab**, além de apoiar o acompanhamento contínuo da evolução dos membros aprovados no laboratório.

A plataforma oferece às lideranças técnicas e à coordenação uma visão estruturada de **habilidades**, **competências** e **desempenho individual**, apoiando decisões baseadas em critérios claros e histórico evolutivo.

---

## 🎯 Principais Funcionalidades

- 📄 **Gestão do processo seletivo:** organização de etapas, inscrições e acompanhamento de candidatos.
- 👤 **Cadastro e perfil de candidatos:** centralização de dados técnicos e histórico de avaliações.
- 🧑‍💻 **Gestão de membros aprovados:** controle estruturado dos integrantes ativos do laboratório.
- 📊 **Avaliações periódicas por competências:** registro sistemático de evolução técnica e comportamental.
- 📈 **Acompanhamento de desempenho individual:** visão longitudinal do progresso de cada membro.
- 🧭 **Apoio à tomada de decisão:** suporte gerencial para lideranças técnicas e coordenação.

---

## 🏗️ Stack Tecnológica

- **Back-end:** Python, Django
- **Banco de Dados:** MySQL
- **Front-end:** HTML5, CSS3, JavaScript, Bootstrap
- **Modelagem & Arquitetura:** UML (Diagrama de Casos de Uso e Diagrama de Classes)

---

## 📐 Modelagem UML

### Diagrama de Casos de Uso
![Diagrama de Casos de Uso — Projeto Prisma](./UseCase%20Diagram.jpg)

### Diagrama de Classes
![Diagrama de Classes — Projeto Prisma](./Class%20Diagram.jpg)

---

## ⚙️ Instalação e Execução Local

### Pré-requisitos
- Python 3.10+
- MySQL 8.0+
- Git

### Passo a passo

```bash
# 1. Clone o repositório
git clone https://github.com/matheus-prof/Prisma.git
cd Prisma

# 2. Crie e ative o ambiente virtual
python -m venv .venv
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
# Linux / macOS
source .venv/bin/activate

# 3. Instale as dependências
pip install -r requirements.txt

# 4. Configure as credenciais do banco MySQL no settings.py / variáveis de ambiente
# e aplique as migrações
python manage.py migrate

# 5. Inicie o servidor de desenvolvimento
python manage.py runserver
```

Acesse a aplicação localmente em `http://127.0.0.1:8000`.

---

## 👤 Autor

**Matheus Marques da Silva Ferreira**  
Full Stack Developer | IT Teacher | Scientific Researcher  
[GitHub](https://github.com/matheus-prof) • [LinkedIn](https://www.linkedin.com/in/matheusmarques-06b5501b2) • [ORCID](https://orcid.org/0009-0004-0772-122X)
