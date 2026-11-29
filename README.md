# Senac-Django-Web-Dev

Meu primeiro CRUD em Django: um cadastro de carros (modelo, marca e ano) com criar, ver, editar e apagar, busca por modelo e paginação. Feito durante o curso de Técnico em Informática do Senac, quando começamos a estudar desenvolvimento web com Python e Django.

*My first Django CRUD: a car registry (model, brand, year) with create, view, edit, delete, search and pagination. Built during my Senac IT technician course.*

## Versões

Cada `.zip` é uma etapa do projeto ao longo das aulas. A mais completa é `Python1.6.0.zip`.

| Arquivo | Etapa |
|---|---|
| `Python1.0.zip` … `Python1.4.0.zip` | versões intermediárias |
| `Python1.6.0.zip` | versão final |

## Rodando

```bash
# extraia Python1.6.0.zip e entre na pasta Python/
python -m venv venv
venv\Scripts\activate          # Windows
pip install django
python manage.py migrate
python manage.py runserver     # http://127.0.0.1:8000
```

## Tecnologias

Python, Django, SQLite, HTML, JavaScript.

## Licença

[PolyForm Noncommercial 1.0.0](LICENSE.md): livre para usar, estudar e modificar para fins não comerciais. Uso comercial ou venda não é permitido sem autorização.
