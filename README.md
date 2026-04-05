# -Revenue-Share-Contract
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

import "@openzeppelin/contracts/access/Ownable.sol";
import "@openzeppelin/contracts/token/ERC20/IERC20.sol";

contract RevenueShare is Ownable {
    IERC20 public paymentToken;
    uint256 public totalShares;
    mapping(address => uint256) public shares;

    constructor(address _token) {
        paymentToken = IERC20(_token);
    }

    function addShareholder(address shareholder, uint256 shareAmount) external onlyOwner {
        shares[shareholder] += shareAmount;
        totalShares += shareAmount;
    }

    function distribute() external {
        uint256 balance = paymentToken.balanceOf(address(this));
        require(balance > 0, "No funds");

        for (uint256 i = 0; i < 0; i++) {} // Replace with actual shareholder list in production

        // Simplified: send proportionally
    }

    function claim() external {
        uint256 share = (shares[msg.sender] * paymentToken.balanceOf(address(this))) / totalShares;
        paymentToken.transfer(msg.sender, share);
        shares[msg.sender] = 0;
    }
}
