## Login page testing scenarios
### Test name: Check success login with normal user
| NR. | Step                                  | Expected result                                       |
| --- | ------------------------------------- | ----------------------------------------------------- |
| 1   | Navigate web app                      | Login screen is presented                             |
| 2   | Provide correct username and password | User is lgged in and redirected to invetory.html page |

### Test Name: Check user can't login with wrong username and password
| NR. | Step                                | Expected result                                                                                                                         |
| --- | ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Navigate web app                    | Login screen is presented                                                                                                               |
| 2   | Provide wrong username and password | User stays on login screen and error message appears saying "Epic sadface: Username and password do not match any user in this service" |

### Test Name: Check user can't login with wrong  password and correct username
| NR. | Step                                  | Expected result                                       |
| --- | ------------------------------------- | ----------------------------------------------------- |
| 1   | Navigate web app                      | Login screen is presented                             |
| 2   | Provide correct username and password | User stays on login screen and error message appears saying "Epic sadface: Username and password do not match any user in this service"|

### Test Name: Check user Login with blocked user 
| NR. | Step                                  | Expected result                                                                                                  |
| --- | ------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| 1   | Navigate web app                      | Login screen is presented                                                                                        |
| 2   | Provide correct username and password | User stays on login screen and error message appears saying "Epic sadface: Sorry, this user has been locked out" |

## Inventory and cart page testing scenarios
### Test name: Check user is able to add a element to cart from inventory-item  page

| NR. | Step                                         | Expected result                                                |
| --- | -------------------------------------------- | -------------------------------------------------------------- |
| 1   | Login with normal user                       | User is logged in successfully and redirected to invetory page |
| 2   | Select "Sauce Labs Bolt T-Shirt" from list   | "Sauce Labs Bolt T-Shirt" is open in full screen page          |
| 3   | click on add to cart button                  | Items is added to cart                                         |
| 4   | Open cart and check element is present there | Cart page is opened and element is present there               |

### Test name: Check user is able to add a element to cart from inventory page
| NR. | Step                                                      | Expected result                                                |
| --- | --------------------------------------------------------- | -------------------------------------------------------------- |
| 1   | Login with normal user                                    | User is logged in successfully and redirected to invetory page |
| 2   | Click "Add to cart" for "Sauce Labs Bolt T-Shirt" element | Item is added to cart                                          | 
| 3   | Open cart and check element is present there              | Cart page is opened and element is present there               |

### Test name: Check  user has no add cart functionality for non existing items 
| NR. | Step                                      | Expected result                                                |
| --- | ----------------------------------------- | -------------------------------------------------------------- |
| 1   | Login with normal user                    | User is logged in successfully and redirected to invetory page |
| 2   | Navigate to "inventory-item.html?id=test" | Error page is open user is not able to find such product       |
| 3   | Check "Add to Cart" button is not present | Add cart button is not available                               |

### Test name: Check user is not able to add an  non existing element to cart 
| NR. | Step                                              | Expected result                                                |
| --- | ------------------------------------------------- | -------------------------------------------------------------- |
| 1   | Login with normal user                            | User is logged in successfully and redirected to invetory page |
| 2   | Navigate to "inventory-item.html?id=test"         | Error page is open user is not able to find such product       |
| 3   | Click on  "Add to Cart" button                    | Item is added to cart                                          |
| 4   | Open Cart and make sure item is not present there | No Item is added to page                                                               |

## Checkout page testing scenarios
### Test name: Check Checkout on process with 1 item 
| NR. | Step                                                             | Expected result                                                | 
| --- | ---------------------------------------------------------------- | -------------------------------------------------------------- |
| 1   | Login with normal user                                           | User is logged in successfully and redirected to invetory page |
| 2   | Click "Add to cart" for "Sauce Labs Bolt T-Shirt" element        | Item is added to cart                                          |
| 3   | Click on  "Add to Cart" button                                   | Item is added to cart                                          |
| 4   | Open Cart and make sure item is present there                    | Item is added to cart                                          |
| 5   | Continue with checkout                                           | We are moved to Checkout page 1                                |     
| 6   | Provide First Name, Last Name and zip code and click on continue | User is redirected to checkout step 2 page                     |     
| 7   | Click on Finish button                                           | User is redirected to checkout complete page                   |       |
| 8   | Click on Back Home page                                          | User is redirected to inventory page                           |

### Test name: Check all data on order is passed correctly
| NR. | Step                                                                                          | Expected result                                                |
| --- | --------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| 1   | Login with normal user                                                                        | User is logged in successfully and redirected to invetory page |
| 2   | Click "Add to cart" for "Sauce Labs Bolt T-Shirt" element                                     | Item is added to cart                                          |
| 3   | Click on  "Add to Cart" button                                                                | Item is added to cart                                          |
| 4   | Open Cart and make sure item is present there                                                 | Item is added to cart                                          |
| 5   | Continue with checkout                                                                        | We are moved to Checkout page 1                                |
| 6   | Provide First Name, Last Name and zip code and click on continue                              | User is redirected to checkout step 2 page                     |
| 7   | Check that price name and all data that was providetn on privios steps is correctly reflected | All data providet is correctly reflected                       |


### Test name: Check Checkout on process with 1 item 
| NR. | Step                                                             | Expected result                                                | 
| --- | ---------------------------------------------------------------- | -------------------------------------------------------------- |
| 1   | Login with normal user                                           | User is logged in successfully and redirected to invetory page |
| 2   | Open Cart and make sure no item is present there                    | No Item is added to cart                                          |
| 3   | Continue with checkout                                           | User Should not be able to checkout on empty cart                                |     

