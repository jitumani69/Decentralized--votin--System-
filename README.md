// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract DecentralizedVoting {
    // Candidate r list
    struct Candidate {
        uint id;
        string name;
        uint voteCount;
    }

    mapping(uint => Candidate) public candidates;
    mapping(address => bool) public hasVoted;

    uint public candidatesCount;
    address public owner;

    constructor() {
        owner = msg.sender;
        // Eiyat Candidate add kora
        addCandidate("Bongaigaon");
        addCandidate("Guwahati");
        addCandidate("Tezpur");
    }

    function addCandidate(string memory _name) private {
        candidatesCount++;
        candidates[candidatesCount] = Candidate(candidatesCount, _name, 0);
    }

    // Vote dibo loi
    function vote(uint _candidateId) public {
        // 1. Agi vote disa ne sai lua
        require(!hasVoted[msg.sender], "Tumi agotei vote disa!");
        // 2. Candidate ase ne sai lua
        require(_candidateId > 0 && _candidateId <= candidatesCount, "Beya Candidate!");

        // 3. Vote diya
        hasVoted[msg.sender] = true;
        candidates[_candidateId].voteCount++;
    }

    // Kun jikise sabo loi
    function getWinner() public view returns (string memory) {
        uint winningVoteCount = 0;
        string memory winnerName = "";
        for (uint i = 1; i <= candidatesCount; i++) {
            if (candidates[i].voteCount > winningVoteCount) {
                winningVoteCount = candidates[i].voteCount;
                winnerName = candidates[i].name;
            }
        }
        return winnerName;
    }
}# Decentralized--votin--System-
# Decentralized Voting System 🗳️Blockchain t Voting! 1 Manuh = 1 Vote, No Cheating!Features:- Double Voting Block- Transparent Result- Winner Auto DeclareTech: Solidity | Ethereum | RemixMade by jitumani69From Bongaigaon, Assam
