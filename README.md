# Banco-de-dados-para-e--comerce
Banco de dados 

A criação de uma solução completa para um e-commerce na nuvem envolve diversos componentes, e abaixo fornecerei uma estrutura básica de código para alguns dos aspectos essenciais, como configuração de banco de dados, autenticação e uma API simples. Para simplificar, vou usar Python com Flask para a API e PostgreSQL como o banco de dados.

# 1. Configuração do Banco de Dados (PostgreSQL)

Você pode utilizar o seguinte script SQL para criar as tabelas necessárias:

```sql
-- script.sql
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL
);

CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    price NUMERIC(10, 2) NOT NULL,
    stock INT DEFAULT 0
);

CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    user_id INT REFERENCES users(user_id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    total NUMERIC(10, 2) NOT NULL
);
```

# 2. API usando Flask

Abaixo está um exemplo básico de uma API para gerenciar usuários e produtos:

```python
# app.py
from flask import Flask, jsonify, request
from flask_sqlalchemy import SQLAlchemy
from werkzeug.security import generate_password_hash, check_password_hash

app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'postgresql://username:password@localhost/ecommerce'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
db = SQLAlchemy(app)

class User(db.Model):
    user_id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(50), unique=True, nullable=False)
    password = db.Column(db.String(255), nullable=False)
    email = db.Column(db.String(100), unique=True, nullable=False)

class Product(db.Model):
    product_id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(100), nullable=False)
    description = db.Column(db.Text)
    price = db.Column(db.Numeric(10, 2), nullable=False)
    stock = db.Column(db.Integer, default=0)

@app.route('/register', methods=['POST'])
def register():
    data = request.get_json()
    hashed_password = generate_password_hash(data['password'])
    new_user = User(username=data['username'], password=hashed_password, email=data['email'])
    db.session.add(new_user)
    db.session.commit()
    return jsonify({'message': 'User created'}), 201

@app.route('/products', methods=['POST'])
def add_product():
    data = request.get_json()
    new_product = Product(name=data['name'], description=data['description'], price=data['price'], stock=data['stock'])
    db.session.add(new_product)
    db.session.commit()
    return jsonify({'message': 'Product added'}), 201

@app.route('/products', methods=['GET'])
def get_products():
    products = Product.query.all()
    return jsonify([{'id': p.product_id, 'name': p.name, 'description': p.description, 'price': p.price, 'stock': p.stock} for p in products])

if __name__ == '__main__':
    db.create_all()  # Create tables
    app.run(debug=True)
```

# 3. Configuração do Ambiente

Para configurar o ambiente virtual e instalar dependências:

```bash
# Crie um ambiente virtual
python -m venv venv
source venv/bin/activate  # Para Linux/Mac
venv\Scripts\activate  # Para Windows

# Instale as dependências
pip install Flask Flask-SQLAlchemy psycopg2-binary
```

# 4. Execução da Aplicação

Depois de criar o banco de dados utilizando o script SQL e configurar o ambiente, inicie a aplicação:

```bash
python app.py
```

# Conclusão

Esse é um ponto de partida básico. Para uma solução completa, você precisará implementar autenticação, validação de dados, tratamento de exceções, caching, entre outros aspectos importantes. Além disso, considere o uso de contêineres (como Docker) e práticas de CI/CD para uma implementação mais robusta.
