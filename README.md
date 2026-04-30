### Parte 1: Exercicios Praticos

#### Exercicio 1: Criacao e Colecoes (O "C" do CRUD)

````javascript
// 1. Criando/Selecionando o banco de dados
use loja_virtual;

// 2. Criando a coleção explicitamente (opcional, mas uma boa prática para configurações avançadas)
db.createCollection("produtos");

// 3. Inserindo um produto simples com insertOne()
db.produtos.insertOne({
  nome: "Smartphone Galaxy A15",
  categoria: "Eletronicos",
  preco: 1299.90,
  marca: "Samsung",
  armazenamento: "128GB",
  cor: "Azul"
});

// 4. Inserindo dois produtos de categorias diferentes com insertMany()
db.produtos.insertMany([
  {
    nome: "MongoDB na Pratica",
    categoria: "Livros",
    preco: 79.90,
    autor: "Joao Silva",
    editora: "Tech Books",
    paginas: 320
  },
  {
    nome: "Camiseta Basica",
    categoria: "Roupas",
    preco: 49.90,
    tamanho: "M",
    cor: "Preta",
    material: "Algodao"
  }
]);
````

#### Exercicio 2: Consultas e Filtros (O "R" do CRUD)

````javascript
// 1. Listar todos os produtos da coleção
db.produtos.find();

// 2. Buscar apenas produtos onde o preço seja superior a 100
// Utilizamos o operador $gt (greater than)
db.produtos.find({ preco: { $gt: 100 } });

// 3. Listar apenas os produtos da categoria Eletrônicos
db.produtos.find({ categoria: "Eletronicos" });

// 4. Busca retornando APENAS o nome e o preço (Projeção)
// O valor 1 inclui o campo, e ocultamos explicitamente o _id com 0
db.produtos.find({}, { nome: 1, preco: 1, _id: 0 });
````

#### Exercicio 3: Atualizacao Dinamica (O "U" do CRUD)

````javascript
// 1. Atualizar o preço de um produto específico
db.produtos.updateOne(
  { nome: "Smartphone Galaxy A15" },
  { $set: { preco: 1199.90 } }
);

// 2. Adicionar um novo campo 'estoque' para TODOS os produtos
// Passamos um filtro vazio {} para aplicar a todos os documentos da coleção
db.produtos.updateMany(
  {},
  { $set: { estoque: 50 } }
);

// 3. Marcar os produtos da categoria Roupas com 'promocao: true'
db.produtos.updateMany(
  { categoria: "Roupas" },
  { $set: { promocao: true } }
);
````

#### Exercicio 4: Exclusao de Dados (O "D" do CRUD)

````javascript
// 1. Remover um produto específico usando deleteOne()
db.produtos.deleteOne({ nome: "Camiseta Basica" });

// 2. Remover todos os produtos de uma categoria usando deleteMany()
db.produtos.deleteMany({ categoria: "Livros" });
````