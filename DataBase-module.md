use datastore;
drop table EvidenceTable;
create table EvidenceTable(id int auto_increment primary key not null,myidentity varchar(50),event_time timestamp,owner_node varchar(20),oper_type varchar(20),simhash varchar(3000),content varchar(4000),remark varchar(50));

create trigger identifierTrigger after insert
on EvidenceTable for each row
update EvidenceTable set  myidentity=CONCAT(myidentity,'_',id);