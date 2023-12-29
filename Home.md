Welcome to the redbelly wiki!
How to run and interact with hello.sol:

# 1. Go to remix: https://remix.ethereum.org/
# 2. Create a new file
![image](https://github.com/elpapo23/redbelly/assets/37315987/7f6e0b45-d3fa-4fec-b15b-d168aaebd231)
# 3. Name it whatever you like I named it hello.sol
# 4. Paste this code in 
`pragma solidity ^0.8.0;

contract HelloWorld {
    string public message;

    constructor() {
        message = "Hello, World!";
    }

    function setMessage(string memory newMessage) public {
        message = newMessage;
    }

    function getMessage() public view returns (string memory) {
        return message;
    }
}
`
# 5. Compile the contract
![image](https://github.com/elpapo23/redbelly/assets/37315987/8e69d5a3-cd65-43f3-b6b2-0bc320eceb87)
# 6. Time to run and deploy contract on to the blockchain, click Injected Metamask (it will prompt you to connect to metamask) once you are done, click deploy
![image](https://github.com/elpapo23/redbelly/assets/37315987/3569f9d0-28cf-484a-9352-6f7446023c80)
# 7. Now comes the fun part, the interacting with the contract, scroll down and you should see the deployed contract 
![image](https://github.com/elpapo23/redbelly/assets/37315987/c856fbfc-492d-4886-9b2d-ae0cebd35b35)
# 8. Click getMessage and you should get current Message (Hello, World! set at default)
![image](https://github.com/elpapo23/redbelly/assets/37315987/e5b8a8e7-2227-49ab-9123-8a3e8e8afdc1)
# 9. Let's change the default message by going to setMessage and typing whatever you'd like and click setMessage and you should get a popup from metamask.
![image](https://github.com/elpapo23/redbelly/assets/37315987/9f197a28-190d-4d57-9d93-1bc9b8b9eb51)
# 10. Click getMessage to get new message!
![image](https://github.com/elpapo23/redbelly/assets/37315987/881c1107-dbfe-437d-badd-e84b5e0e09c0)


