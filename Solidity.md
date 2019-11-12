pragma solidity >=0.4.24 <0.6.0;

contract SimpleSips {
    
    address payable owner;
    
    modifier onlyOwner() {
        require(msg.sender==owner,"Your not allowed to activate");
        _;
    }
    
    struct UserDrinkPasses {
        uint numDrinkPasses;
    }
    
    struct DrinkOrder {
        uint date;
        uint iOne;
        uint iTwo;
        uint iThree;
        uint iFour;
        uint iFive;
        uint iSix;
    }
    
     mapping(address => UserDrinkPasses) public addUserDrinkMapping; 
    
    function addDrinkPasses(address _address, uint _numDrinkPasses) public returns(uint) {
        addUserDrinkMapping[_address].numDrinkPasses+=_numDrinkPasses;
        return(addUserDrinkMapping[_address].numDrinkPasses);
    }
    
    function numDrinkPasses(address _address) public view returns(uint){
        return(addUserDrinkMapping[_address].numDrinkPasses);
    }
    
    mapping(address => DrinkOrder[]) public addDrinkMapping;
    
    function addDrink(address _address, uint _numDrinkPasses,uint _date, uint _iOne, uint _iTwo, uint _iThree, uint _iFour, uint _iFive, uint _iSix) public returns(uint) {
        require(numDrinkPasses(_address)>0,"You need to buy more drink passes");
        addUserDrinkMapping[_address].numDrinkPasses-=_numDrinkPasses;
        addDrinkMapping[_address].push(DrinkOrder(_date,_iOne,_iTwo,_iThree,_iFour,_iFive,_iSix));
        return(numDrinkPasses(_address));
    }
    
    function getDrinkHistoryLength(address _address) public view returns(uint){
        return(addDrinkMapping[_address].length);
    }
    
    function getDrinkHistoryOne(address _address, uint _numDrinks) public view 
    returns 
    (uint[] memory, uint[] memory, uint[] memory, uint[] memory)
    {
        uint[] memory dates = new uint[](_numDrinks);
        uint[] memory iOne = new uint[](_numDrinks);
        uint[] memory iTwo = new uint[](_numDrinks);
        uint[] memory iThree = new uint[](_numDrinks);
        //uint[] memory iFour = new uint[](_numDrinks);
        //uint[] memory iFive = new uint[](_numDrinks);
        //uint[] memory iSix = new uint[](_numDrinks);
        
        for (uint i = 0; i < _numDrinks; i++) {
            dates[i] = addDrinkMapping[_address][i].date;
            iOne[i] = addDrinkMapping[_address][i].iOne;
            iTwo[i] = addDrinkMapping[_address][i].iTwo;
            iThree[i] = addDrinkMapping[_address][i].iThree;
            //iFour[i] = addDrinkMapping[_address][i].iFour;
            //iFive[i] = addDrinkMapping[_address][i].iFive;
            //iSix[i] = addDrinkMapping[_address][i].iSix;
        }
        
        return (dates, iOne, iTwo, iThree);
    }
    
    function getDrinkHistoryTwo(address _address, uint _numDrinks) public view 
    returns 
    (uint[] memory, uint[] memory, uint[] memory)
    {
        //uint[] memory dates = new uint[](_numDrinks);
        //uint[] memory iOne = new uint[](_numDrinks);
        //uint[] memory iTwo = new uint[](_numDrinks);
        //uint[] memory iThree = new uint[](_numDrinks);
        uint[] memory iFour = new uint[](_numDrinks);
        uint[] memory iFive = new uint[](_numDrinks);
        uint[] memory iSix = new uint[](_numDrinks);
        
        for (uint i = 0; i < _numDrinks; i++) {
            //dates[i] = addDrinkMapping[_address][i].date;
            //iOne[i] = addDrinkMapping[_address][i].iOne;
            //iTwo[i] = addDrinkMapping[_address][i].iTwo;
            //iThree[i] = addDrinkMapping[_address][i].iThree;
            iFour[i] = addDrinkMapping[_address][i].iFour;
            iFive[i] = addDrinkMapping[_address][i].iFive;
            iSix[i] = addDrinkMapping[_address][i].iSix;
        }
        
        return (iFour,iFive,iSix);
    }
    
    function killWallet() public onlyOwner {
        selfdestruct(owner);
    }
    
}
