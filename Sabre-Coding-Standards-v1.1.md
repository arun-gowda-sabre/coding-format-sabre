

# Sabre enterprise coding standards for RIQ

# Backdrop
As CodeWalnut took up refactoring of the first version of RIQ, which has received several PR feedbacks from Sabre Enterprise Engineers. This is a distilled master document, so that all future refactoring or coding practices or fresh coding can follow the standards and avoid repetition of the same feedback again and again

| Created On | Created By |
|------------|------------|
| 10/12/2026 | Dhaval & Arun       |

# Purpose
Whenever a developer at RIQ undertakes a refactoring effort or builds a new feature, they should follow these practices. Another key objective is to continuously enrich this knowledge base with any new learnings or insights gained along the way. Over time, it should evolve into the single source of truth that both engineers and AI agents can rely on as a trusted reference.

# High Level Understanding of REST API projects
Project creation - `ro.avro\applications\engines\avro-restapi\src\main\java\com\sabre\avro\engines\restapi\\<project_name>`

Project i.e. rewards should just contain classes which are `RestController`, `Service` and `Validator`. If project consists of multiple logical modules viz. `TaxCode`, `MarketFareConversionRate` than we can have sub-folders within Project for logical grouping.

# Rest Controller within Project
`<>RestController` e.g. `TaxCodeRestController` should - 
1. implement interface `<>Controller` e.g. `TaxCodeRestController`
    - `<>Controller` : consists of business operations along with request and response object. It will also be responsible for request parameter validation (if any)
  
    ``` java
        public interface TaxCodeController<T extends TaxCode, D extends TaxCodeDelete, C extends TaxCodeCatalog> {

            void upsert(@Valid T taxCode);

            EntityModel<C> getAll();

            void delete(@Valid D deleteRequest);
        }

    ```
    - Package info of
        - Controller : `avro-new\ro.avro\applications\components\openapi\src\main\java\com\sabre\avro\components\openapi\api`
        - Request and Response Interface : `avro-new\ro.avro\applications\components\openapi\src\main\java\com\sabre\avro\components\openapi\rest\v1_0`
        - Request and Response Impl : 
            - **Exact mapping of a MongoDB collection** → implemented by the Mongo domain class in
            `ro.avro\applications\components\mongo\src\main\java\com\sabre\avro\components\mongo\domain\<module>`
            e.g. `MongoOptimalPrice implements OptimalPrice`, `MongoOptimalPriceCatalog implements OptimalPriceCatalog`
            - **Not an exact mapping** (extra or derived fields, partial payloads, delete requests, aggregated responses) →
            `<Name>Impl` in `ro.avro\applications\components\openapi\src\main\java\com\sabre\avro\components\openapi\domain\<module>`
            e.g. `OptimalPriceImpl implements OptimalPrice`

    Note - `TaxCode`, `TaxCodeDelete` are interfaces for request object and `TaxCodeCatalog` is an interface for response object. If request and response objects **are exact mapping of MongoDB collection**, these interfaces will be **implemented by** `MongoTaxCode`

    
2. Should have annotations as shown in snippet below
   
    ``` java
        @LogMe
        @Override
        @PreAuthorize(IS_AUTHORIZED) // in RoleDefinitions.java
        @PutMapping(value = RIQ_TAX_CODES_UPSERT, consumes = APPLICATION_JSON_VALUE) // in ServicesDictionary.java
        @ResponseStatus(value = OK)
        public void upsert(@RequestBody MongoTaxCode taxCode) {
            taxCodeService.upsert(taxCode);
        }
    ```
3. If UI needs a response in return from API, API should return `EntityModel` (of spring framework HATEOS) else it would return void
   
    ``` java
        @LogMe
        @Override
        @PreAuthorize(IS_AUTHORIZED)
        @GetMapping(value = RIQ_TAX_CODES_GET, produces = APPLICATION_JSON_VALUE)
        @ResponseStatus(value = OK)
        public EntityModel<MongoTaxCodeCatalog> getAll() {
            return of(taxCodeService.getAll());
        }

        @LogMe
        @Override
        @PreAuthorize(IS_AUTHORIZED)
        @PutMapping(value = RIQ_TAX_CODES_UPSERT, consumes = APPLICATION_JSON_VALUE)
        @ResponseStatus(value = OK)
        public void upsert(@RequestBody MongoTaxCode taxCode) {
        taxCodeService.upsert(taxCode);
        }
    ```
4. Use `AvroDateTime` wherever timestamps are required in whole flow
5. Use **Object.isNull()** and **Object.nonNull()** for null checks.
6. If any constants are required, create a `<project_name>Constants` interface in the following package: `com.sabre.avro.components.openapi.rest.v1_0.<project_name>`
7. mention endpoints in `ComponentApiMap.json` file in `ro.avro\applications\components\mongo\src\main\resources\hep\defaults\`
8. Validation Guidelines

    - Use **Hibernate Validator annotations** (Bean Validation) wherever possible to handle input and request validations.
    - Before any request reaches the service layer or business logic, ensure that all required validations are performed.
    - Use built-in Hibernate validation annotations (e.g., `@NotNull`, `@NotBlank`, `@Size`, `@Email`, etc.) whenever applicable.
    - If a validation requirement cannot be handled using standard annotations, implement **custom validation logic**.
    - All custom validators must be placed in the respective project's `validator` folder/package to maintain proper code organization and consistency.
    - Ensure that invalid requests are rejected before executing any service or business logic.


# Services within Project
`<>Service` e.g. `TaxCodeService` should - 
1. act as an orchestrator to drive the business flow. Validations should be done either as private method or a separate Class with respective validations within the same package
2. Service may use `RestMQ` to push the data to other services

``` java
    @Slf4j
    @Service
    @Validated //if needed add it
    public class TaxCodeService {

    @Resource
    private MongoTaxCodeDao taxCodeDao;

    @Resource(name = "mongoTaxConversionRateDao")
    private MongoTaxConversionRateDao taxConversionRateDao;

    @Resource
    private TaxCodeValidator taxCodeValidator;

    public void upsert(@NotNull MongoTaxCode mongoTaxCode) {
        String uniqueId = mongoTaxCode.getUniqueId();

        if (StringUtils.isBlank(uniqueId)) {
            processInsertRequest(mongoTaxCode);
            return;
        }

        processUpdateRequest(mongoTaxCode);
    }
```
3. Add production level logs to functionality for proper logging and whenver any request fileds are used in logs please wrap with Encode.forJava()

# DAO within Project
1. `<>Dao` will always extend `com.sabre.avro.components.mongo.dao.domain.DomainDao`. E.g. TaxCodeDao
2. Will inject `<>Adapter` to transform objects from MongoDB to the return type expected by Service class

``` java
    // Insert
    @LogMe
    @Retry(exceptions = {MongoCommandException.class}, type = MONGO)
    public void insert(MongoTaxCode mongoTaxCode) {
    if (Objects.isNull(mongoTaxCode.getEffectiveTimeStamp())) {
        mongoTaxCode.setEffectiveTimeStamp(resolveTimeStamp(mongoTaxCode.getEventTimeStamp()));
    }

    mongoTaxCode.setExpiryTimeStamp(AvroDateTime.MAX_VALUE);
    insert(TaxCode, mongoTaxCode, TaxCode.name());
    }

    // Find by attribute
    @LogMe
    @Retry(exceptions = {MongoCommandException.class}, type = MONGO)
    public List<MongoTaxCode> findByTaxCode(String taxCode) {
    DBObject currentTaxCodeQuery = buildCurrentTaxCodeQuery(taxCode);
    DBCursor cursor = mongoDao.find(TaxCode, currentTaxCodeQuery);
    return taxCodeAdapter.convertToTaxCodes(cursor);
    }
```
3. should use `QueryBuilder` to custom query in MongoDao

``` java
    private DBObject someQueryXYZ() {
        return new QueryBuilder()
            .put(TAX_CODE).notEquals(null)
            .put(EXPIRY_TIME_STAMP).is(AvroDateTime.MAX_VALUE.toDate())
            .get();
    }
```
4. should use `DBCursor` using MongoDao class present in `com.sabre.avro.components.mongo.dao`
5. All public methods should have ` @LogMe` and `@Retry` annotations with exceptions

``` java
    @LogMe
    @Retry(exceptions = {MongoCommandException.class}, type = MONGO)
    public List<MongoTaxCode> findByUniqueIds(List<String> uniqueIds) {
        DBObject currentUniqueIdsQuery = buildCurrentUniqueIdsQuery(uniqueIds);
        DBCursor cursor = mongoDao.find(TaxCode, currentUniqueIdsQuery);
        return taxCodeAdapter.convertToTaxCodes(cursor);
    }
```
6. All Dao class annotation with `@IndexedDomain` and it's value should present in DomainName enum in `com.sabre.avro.components.openapi.domain`

``` java
    @Component
    @Slf4j
    @Setter
    @IndexedDomain(TaxCode)
    public class MongoTaxCodeDao extends DomainDao 
```
7. Domain Objects e.g. `MongoTaxCode` should
- extend Sabre's ` com.sabre.avro.components.mongo.domain.DBObjectProxy`
- implement interface e.g. `TaxCode` and `com.sabre.avro.components.openapi.rest.v1_0.TimeSeriesDocument`
- setEffectiveTimeStamp, setExpiryTimeStamp and setEventTimeStamp should use putAsDate from DbObjectProxy
8. In Dao class create a private methods for Query builder and DBCursor 

# Index
1. Each MongoDB entity should have its corresponding index file in the following directory: `ro.         avro\applications\components\mongo-indexes\src\main\resources\indexes`
2. Indexes should be created based on the fields used in the query builders within the respective `Mongo<>Dao` classes. Group the fields appropriately to create compound indexes where necessary.
3. TTL indexes should be created on fields containing timestamps, with the expireAfterSeconds property explicitly specified.


# TestCase
1. Test case files should be present in respective test folder
ex: for restapi `ro.avro\applications\engines\avro-restapi\src\test\groovy\com\sabre\avro\engines\restapi\\<project_name>`
2. In test cases should be follow single quotes 
ex: 
```
 @Unroll
   def 'should delegate to the service when tax code is upserted with #scenario'() {
      given:
      MongoTaxCode taxCodeUpsertRequest = new MongoTaxCode(uniqueId: uniqueId, taxCode: 'YQ')

      when:
      taxCodeController.upsert(taxCodeUpsertRequest)

      then:
      1 * taxCodeService.upsert(taxCodeUpsertRequest)

      where:
      scenario         | uniqueId
      'no uniqueId'    | null
      'a uniqueId'     | '11111111-1111-4111-8111-111111111111'
   }
```

3. Use Groovy syntax for object creation
ex:
```
    new MongoTaxCode(
              taxCode: 'YQ', 
              taxApplication: taxApplication, 
              taxDescription: 'Fuel');
```


# Yet to be elaborated
- Exception Handling (field level validation with messages etc.) at controller level
    - exception handling at service level
- LogMe : annotation
- @Resource in Controller - used for bean injection via jakarta CDI
- RestMQ
- Req and response object package - when they are not exposed as mongodb entities
- @Filterable in MongoTaxCode 
- @IndexedDomain in MongoTaxCodeDao
- searching
    1. @SearchCriteriaParam annotation 
    2. SearchCriteria class 
    3. FilterQueryBuilder class
    4. executeAggregateQuery(search query method) in MongoDao
- Discussion about Logging in codes
- Max number of records/row for file upload inmfcr and tcr

# To be clarified
- upsert vs insert / update : Is single API for insert and updated applicable for Spring HATEOS based exposed MongoDB entities or is it applicable for normal API endpoints (which are not based on Spring HATEOS)

