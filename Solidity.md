pragma solidity >=0.4.24 <0.6.0;
//key concepts:
//setting up an administrator modifier for core functions
//mappings to allow and disallow addresses to send funds
//nesting structs inside mappings to allow for logging of additional data such as who money is sent to

contract SimpleSips {
    
    address payable owner;
    
    modifier onlyOwner() {
        require(msg.sender==owner,"Your not allowed to activate");
        _;
    }
    
    struct Users {
        string firstName;
        string lastName;
        int numDrinkPasses;
    }
    
    struct DrinkOrder {
        int date;
        int ingredientOne;
        int ingredientTwo;
        int ingredientThree;
        int ingredientFour;
        int ingredientFive;
        int ingredientSix;
    }
    
     mapping(address => Users) public addNewUserMapping;   
     
     function addNewUser(address _address, string _firstName, string _lastName, int _numDrinkPasses) public onlyOwner {
        addNewUserMapping[_address].firstName = _fristName;
        addNewUserMapping[_address].lastName = _lastName;
        addNewUserMapping[_address].numDrinkPasses = _numDrinkPasses;
    }

    
    function killWallet() public onlyOwner {
        selfdestruct(owner);
    }
    
}

