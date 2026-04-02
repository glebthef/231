

insert into "books"(name,pages,price,publishdate , authorid ,themeid) values ('grgokpghk', 155, 2, '2024-05-20 10:00:00', 1,1)
insert into authors(name,surname,countryid) values('Avtor1', 'Grarat', 1);
insert into sales(price,quantity,saledate,bookid,shopid) values (21, 33, '2024-06-20 10:00:00', 2,1)
insert into shops(name,countryid) values('shop1', 1)
insert into "themes" (name) values('детектив');


select * from books where pages>500 and pages <650;
select * from books where "name" like "A%" or "name" like "3%";
--Показать все книги жанра «Детектив», количество проданных книг более 30 экземпляров.
select * from books left join themes t on t.name = 'детектив' inner join sales s on s.quantity >30;
select * from books where "name" like "Microsoft%";
select books.name,themes.name,authors.name,authors.surname as allBooks where books.price / books.pages < 65;
select * from books where "name" like '% % % % ';
                                  
