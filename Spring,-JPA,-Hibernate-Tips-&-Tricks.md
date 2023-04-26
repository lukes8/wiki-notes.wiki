### How to update status of entity in async Thread

> Everything you need is just to create new transactional piece of code and not use @Transactional on your method.
>
> With this you can manually take care about whole transaction even it is not best practice.

```

@Autowired private EntityManager entityManager;

void method() {

StatelessSession session = entityManager.unwrap(Session.class).getSessionFactory.openStatelessSession();
Transaction tx = session.getTransactio();
tx.begin();
try {
  Query query = session.createQuery("select r from DownloadStatus r where r.id = :id");
  DownloadStatus status = (DownloadStatus) query.setParameter('id', someId).uniqueResult();

  status.setProgress(55);
  session.update(status);

  for ( int i=0; i<100000; i++ ) {
    Item item = new Item(...);
    session.insert(item);
  }
  tx.commit();
} finally {
  session.close();
}


}
```