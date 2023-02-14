# Services

## Tasks of Services

- Receive RequestDTOs (from Providers or ViewModels)
- Forward RequestDTOs to the ApiClient
- Receive ResponseDTOs from ApiClient
- Redirect ResponseDTOs (to the Provider or the ViewModel)
- If necessary, catch exceptions and return a corresponding error message

## How is a service created?

### 1. Create DTOs

**RequestDTO**

1. Open input console
2. Navigate to the following path: `\lib\data\dto\requests`
3. Run the following command: `mason make request_dto`
4. Follow the prompt instructions
5. On further details on how to use this mason brick, see: [RequestDTO](https://github.com/DevFreeze/free_tea_bricks/tree/master/bricks/request_dto)

**ResponseDTO**

1. Open input console
2. Navigate to the following path: `\lib\data\dto\responses`
3. Run the following command: `mason make response_dto`
4. Follow the prompt instructions
5. On further details on how to use this mason brick, see: [ResponseDTO](https://github.com/DevFreeze/free_tea_bricks/tree/master/bricks/response_dto)

### 2. Create/extend service class

_Execute only one of the following two steps!_

**Create Service Class**

1. Open input console
2. Navigate to the following path: `\lib\data\services`
3. Run the following command: `mason make service_class`
4. Follow the prompt instructions

**Extend Service class**

1. Open input console
2. Navigate to the following path: `\lib\data\services`
3. Run the following command: `mason make service_function --on-conflict append`
4. Follow the prompt instructions