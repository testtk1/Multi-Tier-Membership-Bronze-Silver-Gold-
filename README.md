# Multi-Tier-Membership-Bronze-Silver-Gold-
Multi‑Tier Membership (Bronze / Silver / Gold)
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract MembershipTier {
    enum Tier { None, Bronze, Silver, Gold }
    mapping(address => Tier) public level;

    function joinBronze() public payable { require(msg.value == 0.01 ether); level[msg.sender] = Tier.Bronze; }
    function joinSilver() public payable { require(msg.value == 0.05 ether); level[msg.sender] = Tier.Silver; }
    function joinGold()   public payable { require(msg.value == 0.1 ether);  level[msg.sender] = Tier.Gold; }
}
