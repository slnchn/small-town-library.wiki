## Хранение книг

### Основная проблема хранения книг.

Пользователь хочет прочитать "Преступление и наказание".  
"Преступление и наказание" в библиотеке доступно как самостоятельная книга; сборник, содержащий краткие содержания книг школьной программы; огромный том романов Достоевского и т.д.  
В результатах запроса "Преступление и наказание" должны быть все эти бумажные книги.
Кроме того, часть этих бумажных книг может быть несколько, и часть из них может быть на руках.  

### Как тогда хранить книги?

Таблица с данными об абстрактных книгах
```sql
drop table if exists small_town_library.abstract_books;
create table small_town_library.abstract_books (
  id int primary key auto_increment,
  name varchar(255) not null,
  description varchar(255) default '',
  author_id int not null
) default charset = 'utf8';
```

Таблица с хранимыми бумажными книгами
```sql
create table small_town_library.physical_books (
  id int primary key auto_increment,
  name varchar(255) not null,
  description varchar(255) default '',
  publishing_date date default '1991-01-01',
  author_id int not null
) default charset = 'utf8';
```

Таблица соответствия абстрактных книг бумажным
```sql
create table small_town_library.m2m_abstract_books_physical_books (
  id int primary key auto_increment,
  abstract_book_id int not null,
  physical_book_id int not null,
  
  foreign key (abstract_book_id) references small_town_library.abstract_books (id) on delete cascade,
  foreign key (physical_book_id) references small_town_library.physical_books (id) on delete cascade
) default charset = 'utf8';
```
