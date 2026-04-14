DROP DATABASE IF EXISTS dat_hang;

CREATE DATABASE dat_hang;
USE dat_hang;

CREATE TABLE customer (
	customer_id INT PRIMARY KEY,
    customer_name VARCHAR(50) NOT NULL,
    customer_email VARCHAR(50) UNIQUE
);

CREATE TABLE orders (
	order_id INT PRIMARY KEY AUTO_INCREMENT,
    order_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    total_amount BIGINT NOT NULL CHECK (total_amount >= 0),
    customer_id INT NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customer(customer_id)
);