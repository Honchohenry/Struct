# Struct

contract Structs {
     
     struct PaymentReceivedStruct{
        address from;
        uint amount;
     }

    PaymentReceivedStruct public payment;

    function payContract() public payable {
        payment = PaymentReceivedStruct(msg.sender,msg.value);
    }
}
