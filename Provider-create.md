CREATE TABLE provider
(
  id bigint NOT NULL,
  code character varying(255),
  name character varying(255),
  address character varying(255),
  fiscal_number character varying(255),
  telephone character varying(255),
  is_active boolean,
  status integer,
  tradename character varying(255),
  city character varying(255),
  CONSTRAINT provider_pk PRIMARY KEY (id)
)
WITH (
  OIDS=FALSE
);
ALTER TABLE provider
  OWNER TO postgres;
