1º passo:
abrir o docker aplicação

2º passo:
executar na tela preta do windowns/powershell

docker pull mysql:8.0

3º docker run --name qualque-nome -e MYSQL_ROOT_PASSWORD_senhan -p 3306:3306 -d mysql:8,0

dbehaver: 01/09/2026

CREATE DATABASE IF NOT EXISTS aula;

USE aula;

CREATE TABLE IF NOT EXISTS alunos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    senha VARCHAR(255) NOT NULL
);
