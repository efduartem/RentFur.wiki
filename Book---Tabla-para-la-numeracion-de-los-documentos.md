-- Table: book  
-- DROP TABLE book;  
CREATE TABLE book(  
id bigint NOT NULL,  
type integer NOT NULL,  
branch character varying(255) NOT NULL,  
printer character varying(255) NOT NULL,  
last_value character varying NOT NULL,  
fiscal_stamp_number character varying(255) NOT NULL,  
validity_start_date timestamp without time zone NOT NULL,  
validity_finish_date timestamp without time zone NOT NULL,  
start_number integer NOT NULL,  
end_number integer NOT NULL,  
CONSTRAINT book_pk PRIMARY KEY (id),  
CONSTRAINT type_stamp_unique UNIQUE (type, fiscal_stamp_number)  
)  
WITH (  
OIDS=FALSE  
);  
ALTER TABLE book  
OWNER TO postgres;