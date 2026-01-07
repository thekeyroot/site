
# Projeto Finanças

Olá a pessoal, sejam bem vindos!
Hoje vou apresentar para vocês o inicio de uma serie de vídeos, onde vamos construir um Gerenciador Financeiro.
Esse projeto será publico, ou seja, vocês poderão acessa-lo.
Basta conferir os links na descrição.
O objetivo desse vídeo em especifico é introduzir o primeiro módulo do projeto, que é o cadastro dos dados.
Para isso será utilizado a linguagem Python juntamente com o framework Django, por conta dele ter um painel administrativo simples, de rápida configuração para realizarmos as operações básicas de criação, leitura, atualização e deleção dos dados.
Temos como requisitos desse primeiro módulo cadastrar movimentações financeiras como: 

- Transferências Bancarias
- Compras no Crédito
- Agendamentos
- Pagamento no Dinheiro Físico

Ou seja, o sistema deverá ser capaz de registrar movimentações que **"tem"** e **"não tem"** efeito imediato no nosso saldo.

Um exemplo de transação que tem efeito imediato é o PIX, já o Cartão de Crédito não tem efeito imediato.

Então para a construção do nosso primeiro modulo necessitaremos duas tabelas, a de **Pendências** e a de **Transações**. 
Pendencias para as movimentações não imediatas e Transações para as imediatas. Tendo como principal diferença entre elas no lado da tabela de Pendencias a existência de campos como um boolean para informar se a pendencia foi compensada e uma chave estrangeira para a transação na qual ela foi compensada.

Porem para uma organização melhor criaremos outras duas tabelas auxiliares como a de Categorias e a de Carteiras. Trazendo assim uma visão mais clara de onde temos nosso dinheiro e para onde ele está sendo destinado.

Com isso segue o perfil para ver os próximos episódios e curta e compartilhe e comente sugestões do que vocês gostariam de ver por aqui também. Valeu!

**FLUXO**

![Fluxo](fluxo-financas.png)

**ESTRUTURA**

![Estrutura do Diretório](estrutura-pastas-django.png)

**PYTHON**

```bash
sudo apt install python3.13-full
```

**ENV**

```bash
python3 -m venv env

source env/bin/activate
```

**DJANGO**

```bash
pip install Django
```

**PROJETO**

```bash
django-admin startproject finance
```

**APP**

```bash
cd finance

python manage.py startapp wallet
```

**SETTINGS**

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'wallet',
]

ALLOWED_HOSTS = [
    "lucas.dnos.com.br",
    "vitoria.dnos.com.br",
    "localhost",
    "127.0.0.1",
    "192.168.68.70",
]

CSRF_TRUSTED_ORIGINS = ["https://lucas.dnos.com.br", "https://vitoria.dnos.com.br"]
``` 


```mermaid
---
title: Transações
---
erDiagram
	direction LR
    Transaction }o--|| Category : pertence
    Transaction }o--|| Wallet : origem
    Pending }o--|| Category : pertence
    Pending }o--|| Wallet : origem
    Pending }o--o| Transaction : pago
    
    Category {
	    string name
    }
    Wallet {
	    string name
    }
    Transaction:::green {
	    decimal value
	    text description
	    url link_nf
	    datetime date_time 
    }
    Pending:::red {
	    decimal value
	    text description
	    url link_nf
	    datetime date_time
	    boolean payed
    }
    
    classDef red stroke:#f00
    classDef green stroke:#0f0
```

**MODELS**

```python
from django.db import models
from django.utils import timezone


class Category(models.Model):
    name = models.CharField(max_length=32)

    def __str__(self):
        return self.name


class Wallet(models.Model):
    name = models.CharField(max_length=32)

    def __str__(self):
        return self.name


class Transaction(models.Model):
    value = models.DecimalField(max_digits=7, decimal_places=2)
    category = models.ForeignKey(Category, on_delete=models.PROTECT)
    description = models.TextField()
    link_nf = models.URLField(null=True, blank=True)
    date_time = models.DateTimeField(default=timezone.now)
    wallet = models.ForeignKey(Wallet, on_delete=models.PROTECT)

    def __str__(self):
        return f"{self.pk}"


class Pending(models.Model):
    value = models.DecimalField(max_digits=7, decimal_places=2)
    category = models.ForeignKey(Category, on_delete=models.PROTECT)
    description = models.TextField()
    link_nf = models.URLField(null=True, blank=True)
    date_time = models.DateTimeField(default=timezone.now)
    wallet = models.ForeignKey(Wallet, on_delete=models.PROTECT)
    payed = models.BooleanField()
    movement = models.ForeignKey(
        Transaction, on_delete=models.PROTECT, null=True, blank=True
    )

    def __str__(self):
        return f"{self.pk}"
```

**ADMIN**

```python
from django.contrib import admin
from .models import Category, Transaction, Wallet, Pending


@admin.register(Category)
class CategoryAdmin(admin.ModelAdmin):
    pass


@admin.register(Wallet)
class WalletAdmin(admin.ModelAdmin):
    pass


@admin.register(Transaction)
class TransactionAdmin(admin.ModelAdmin):
    list_display = ["value", "category", "wallet", "date_time", "description"]
    list_filter = ["date_time", "wallet", "category"]


@admin.register(Pending)
class PendingAdmin(admin.ModelAdmin):
    list_display = [
        "value",
        "category",
        "wallet",
        "date_time",
        "description",
        "payed",
    ]
    list_filter = ["payed", "date_time", "wallet", "category"]
```

**RODAR A APLICAÇÃO**

```bash
python manage.py makemigrations

python manage.py migrate

python manage.py createsuperuser

python manage.py runserver
```