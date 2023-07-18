![foodterest schema](https://res.cloudinary.com/dr1ekjmf4/image/upload/v1689687670/Screen_Shot_2023-07-18_at_6.20.31_AM_luage7.png) 





CREATE TABLE "pinboard"(
    "id" INTEGER NOT NULL,
    "pin_id" INTEGER NOT NULL,
    "board_id" INTEGER NOT NULL
);
ALTER TABLE
    "pinboard" ADD PRIMARY KEY("id");
CREATE TABLE "pins"(
    "id" INTEGER NOT NULL,
    "title" VARCHAR(30) NOT NULL,
    "description" VARCHAR(500) NOT NULL,
    "ingridients" VARCHAR(255) NOT NULL,
    "time" VARCHAR(10) NOT NULL,
    "user_id" INTEGER NOT NULL
);
ALTER TABLE
    "pins" ADD PRIMARY KEY("id");
CREATE TABLE "user"(
    "id" INTEGER NOT NULL,
    "first_name" VARCHAR(255) NOT NULL,
    "last_name" VARCHAR(255) NOT NULL,
    "email" VARCHAR(255) NOT NULL,
    "user_name" VARCHAR(255) NOT NULL,
    "password" VARCHAR(255) NOT NULL,
    "image_url" VARCHAR(255) NOT NULL
);
ALTER TABLE
    "user" ADD PRIMARY KEY("id");
CREATE TABLE "comments"(
    "id" INTEGER NOT NULL,
    "comment" VARCHAR(255) NOT NULL,
    "pin_id" INTEGER NOT NULL,
    "user_id" INTEGER NOT NULL
);
ALTER TABLE
    "comments" ADD PRIMARY KEY("id");
CREATE TABLE "boards"(
    "id" INTEGER NOT NULL,
    "user_id" INTEGER NOT NULL,
    "description" VARCHAR(255) NOT NULL,
    "title" VARCHAR(255) NOT NULL
);
ALTER TABLE
    "boards" ADD PRIMARY KEY("id");
CREATE TABLE "images"(
    "id" INTEGER NOT NULL,
    "image_url" VARCHAR(255) NOT NULL,
    "title" VARCHAR(255) NOT NULL,
    "pin_id" INTEGER NOT NULL
);
ALTER TABLE
    "images" ADD PRIMARY KEY("id");
ALTER TABLE
    "comments" ADD CONSTRAINT "comments_pin_id_foreign" FOREIGN KEY("pin_id") REFERENCES "pins"("id");
ALTER TABLE
    "images" ADD CONSTRAINT "images_pin_id_foreign" FOREIGN KEY("pin_id") REFERENCES "pins"("id");
ALTER TABLE
    "pinboard" ADD CONSTRAINT "pinboard_pin_id_foreign" FOREIGN KEY("pin_id") REFERENCES "pins"("id");
ALTER TABLE
    "pinboard" ADD CONSTRAINT "pinboard_pin_id_foreign" FOREIGN KEY("pin_id") REFERENCES "pins"("id");
ALTER TABLE
    "pins" ADD CONSTRAINT "pins_user_id_foreign" FOREIGN KEY("user_id") REFERENCES "user"("id");
ALTER TABLE
    "boards" ADD CONSTRAINT "boards_user_id_foreign" FOREIGN KEY("user_id") REFERENCES "user"("id");
ALTER TABLE
    "comments" ADD CONSTRAINT "comments_user_id_foreign" FOREIGN KEY("user_id") REFERENCES "user"("id");
ALTER TABLE
    "pinboard" ADD CONSTRAINT "pinboard_board_id_foreign" FOREIGN KEY("board_id") REFERENCES "boards"("id");