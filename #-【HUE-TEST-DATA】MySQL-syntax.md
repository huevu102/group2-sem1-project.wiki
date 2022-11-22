create table group2_test_categories(
	id int AUTO_INCREMENT PRIMARY KEY,
    name varchar(100) NOT NULL,
    sub_category(100) NOT NULL
);


create table group2_test_products(
	id int AUTO_INCREMENT PRIMARY KEY,
    name varchar(255) NOT NULL,
    price decimal NOT NULL CHECK (price > 0),
    description text,
    stock int NOT NULL CHECK (stock >= 0),
    thumb varchar(255),
    category_id int NOT NULL,
    FOREIGN KEY (category_id) REFERENCES group2_test_categories(id),
    material varchar(100),
    jewellery_type varchar(100),
    collection varchar(100),
    size float
);


create table group2_test_medias(
	id int AUTO_INCREMENT PRIMARY KEY,
    url varchar(255) NOT NULL,
    product_id int,
    FOREIGN KEY (product_id) REFERENCES group2_test_products (id)
);


create table group2_test_customers(
	id int AUTO_INCREMENT PRIMARY KEY,
    name varchar(255) NOT NULL,
    phone varchar(20) NOT NULL,
    email varchar(100),
    address varchar(255) NOT NULL
);


create table group2_test_shipping_methods(
	id int AUTO_INCREMENT PRIMARY KEY,
    shipping_method varchar(255) NOT NULL UNIQUE
);


create table group2_test_payment_methods(
	id int AUTO_INCREMENT PRIMARY KEY,
    payment_method varchar(255) NOT NULL UNIQUE
);


create table group2_test_orders(
	code int AUTO_INCREMENT PRIMARY KEY,
    order_date datetime NOT NULL,
    grand_total decimal NOT NULL,
    customer_id int NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES group2_test_customers (id),
    status varchar(100),
    shipping_id int NOT NULL,
    FOREIGN KEY (shipping_id) REFERENCES group2_test_shipping_methods (id),
    shipping_fee decimal NOT NULL,
    payment_id int NOT NULL,
    FOREIGN KEY (payment_id) REFERENCES group2_test_payment_methods (id),
    receiver_name varchar(255) NOT NULL,
    receiver_phone varchar(20) NOT NULL,
    shipping_address varchar(255) NOT NULL
);


create table group2_test_order_items(
    order_code int NOT NULL,
    FOREIGN KEY (order_code) REFERENCES group2_test_orders (code),
    product_id int NOT NULL,
    FOREIGN KEY (product_id) REFERENCES group2_test_products (id),
    quantity int NOT NULL CHECK (quantity > 0),
    price decimal CHECK (price > 0)
);


create table group2_test_reviews(
    customer_id int NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES group2_test_customers (id),
    product_id int NOT NULL,
    FOREIGN KEY (product_id) REFERENCES group2_test_products (id),
    comment text,
    star_rate int
);