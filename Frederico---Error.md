## org.hibernate.PersistentObjectException: detached entity passed to persist: AGOS.AGOS.entity.Obra

Esse erro ocorria quando eu vinculava o cadastro de um novo item na entity Item com um Id de uma obra ja cadastrada então pesquisando achei no stack overflow que tinha que tirar cascade = CascadeType.All  como estava e usar cascade = CascadeType.MERGE essa especifiçao serve para atualizar o cambo idObra no item quando a obra for atualizada 

# Stack Overflow : https://stackoverflow.com/questions/6378526/org-hibernate-persistentobjectexception-detached-entity-passed-to-persist
This exists in @ManyToOne relation. I solved this issue by just using CascadeType.MERGE instead of CascadeType.PERSIST or CascadeType.ALL. Hope it helps you.

@ManyToOne(cascade = CascadeType.ALL)
@JoinColumn(name="updated_by", referencedColumnName = "id")
private Admin admin;
Solution:

@ManyToOne(cascade = CascadeType.MERGE)
@JoinColumn(name="updated_by", referencedColumnName = "id")
private Admin admin;