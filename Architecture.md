# Application layer
The application layer contains three services. 
- A [DateService](https://github.com/Neil98/price-calculator/blob/main/backend/application/backend.application/DateService.cs) which abstracts the retrieval of the date (for better testability).
- A [PersistedDataService](https://github.com/Neil98/price-calculator/blob/main/backend/application/backend.application/PersistedDataService.cs) responsible for calling repository methods to save and get data from the database.
- A [PriceService](https://github.com/Neil98/price-calculator/blob/main/backend/application/backend.application/PriceService.cs) which gets the prices from all the configured partners, and returns the cheapest one. 

# Partners
Partner code is maintained in a separate class library [`backend.partners`](https://github.com/Neil98/price-calculator/tree/main/backend/partners). A partner implements the following interface. 
```
	public interface IPartner
	{
		ValidationResult Validate(PriceRequest priceRequest);
		decimal Calculate(PriceRequest priceRequest);
	}
```
But the Partner class itself is responsible only for mapping contract objects to domain objects. It then delegates the business logic to the domain layer. 

Apart from the Partner implementation, a [PartnerFactory](https://github.com/Neil98/price-calculator/blob/main/backend/partners/backend.partners/PartnerFactory.cs) is also implemented. This is not used at runtime per se, it is only invoked at service registration before the application starts. This returns three instances of the `Partner` class, each having different validation and calculation parameters. 

## Adding a Partner
Adding a new partner is as simple as adding a new factory method in the [`PartnerFactory`](https://github.com/Neil98/price-calculator/blob/main/backend/partners/backend.partners/PartnerFactory.cs) and [registering it the service collection](https://github.com/Neil98/price-calculator/blob/426eddbeb26e8aa3011f10cbd214506d17575e75/backend/partners/backend.partners/ServiceCollectionExtensions.cs#L14).

# Domain
The domain layer holds the crux of the application. It's where the validation of requests and calculation of prices take place. These are separated into two class libraries ([`backend.domain.calculation`](https://github.com/Neil98/price-calculator/tree/main/backend/domain/backend.domain.calculation), [`backend.domain.validation`](https://github.com/Neil98/price-calculator/tree/main/backend/domain/backend.domain.validation)), with a common [`backend.domain`](https://github.com/Neil98/price-calculator/tree/main/backend/domain/backend.domain) holding shared classes.

The validation and calculation parameters of partners are represented by `Ranges` and `Limits`, depicted in the illustration below:
<img src="https://user-images.githubusercontent.com/23082074/204646928-fbb7bb17-3e5d-43b9-b83d-c5fab64e6772.png" width="750">

## Calculation
Starting off with the calculation part, a [`Calculator`](https://github.com/Neil98/price-calculator/blob/main/backend/domain/backend.domain.calculation/Calculator.cs) has two [`ICalculationLogic`](https://github.com/Neil98/price-calculator/blob/main/backend/domain/backend.domain.calculation/CalculationLogic/ICalculationLogic.cs) instances. One for weight-based calculation, and the other for dimension-based. It calculates both and then returns the maximum.

A [`CalculationLogic`](https://github.com/Neil98/price-calculator/blob/main/backend/domain/backend.domain.calculation/CalculationLogic/CalculationLogic.cs) instance has a list of `PriceBrackets` ordered ascendingly by price. When a value (weight/dimension) is sent for price calculation, it returns the price of the first bracket where the value fits.
```
	public class PriceBracket
	{
		public Range Range;
		public decimal Price;
        }
```
<img src="https://user-images.githubusercontent.com/23082074/204650245-0d278bf1-07fe-4ea2-8d92-03e733369bba.png" width="750">

Extending this, a [`CalculationLogicWithExtraRate`](https://github.com/Neil98/price-calculator/blob/main/backend/domain/backend.domain.calculation/CalculationLogic/CalculationLogicWithExtraRate.cs) handles those scenarios where a partner has an additional rate for a each extra kilogram of weight after the last bracket for example. 

## Validation
The validation utilises the same concepts. It reuses the `Range` class, wherein a [`RequestValidator`](https://github.com/Neil98/price-calculator/blob/main/backend/domain/backend.domain.validation/RequestValidator.cs) would have two ranges (weight and volume), and the validator simply checks that a request falls within both.

# Infrastructure
The infrastructure layer holds the definition of the entities' being saved in the database, and utilises `Entity Framework` to abstract data access. Apart from the basic EF setup, a repository class is added to act as a further abstraction from EF for the application layer.

`SQLite` is currently used as the underlying database technology, since this project is not intended to be deployed on any complex platforms, and is only used for experimenting, showcasing and gaining knowledge. If the need arises for a more scalable database technology, it would be easy to exchange for another one via different Entity Framework packages.

# Unit Tests
By injecting dependencies via the constructor it was ensure that the code is testable as much as possible. `Moq` is used to mock the dependencies we're not concerned about in any given test. While classes such as contract and repository classes which have nothing to test, were decorated with the `ExcludeFromCodeCoverageAttribute`.

Coverage:

![image](https://user-images.githubusercontent.com/23082074/204653966-21786303-00bf-40f7-b862-0e4e75af087e.png)
