# ReentrancyGuard-Dutch-Auction
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v5.0.0/contracts/security/ReentrancyGuard.sol";

contract DutchAuction is ReentrancyGuard {
    uint256 public startPrice = 1 ether;
    uint256 public endPrice = 0.1 ether;
    uint256 public startTime;
    uint256 public duration = 1 days;
    uint256 public totalSupply = 100;
    uint256 public sold;

    constructor() {
        startTime = block.timestamp;
    }

    function getCurrentPrice() public view returns (uint256) {
        if (block.timestamp >= startTime + duration) return endPrice;
        uint256 elapsed = block.timestamp - startTime;
        return startPrice - ((startPrice - endPrice) * elapsed / duration);
    }

    function buy(uint256 quantity) public payable nonReentrant {
        require(sold + quantity <= totalSupply, "Not enough supply");
        uint256 price = getCurrentPrice() * quantity;
        require(msg.value >= price, "Insufficient payment");
        sold += quantity;
        // mint NFT or token here
        if (msg.value > price) payable(msg.sender).transfer(msg.value - price);
    }
}
