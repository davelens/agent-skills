---
url: https://comeonin.hexdocs.pm/Comeonin.BehaviourTestHelper.html
title: Comeonin.BehaviourTestHelper — Comeonin v5.5.1
words: 337
---
Search documentation of Comeonin

Settings

View Source Comeonin.BehaviourTestHelper (Comeonin v5.5.1)

Test helper functions for Comeonin behaviours.

[](#summary)Summary

Functions

add\hash\creates\map(module, password) deprecated

Checks that the addhash/2 function creates a map with the passwordhash set.

ascii\passwords()

List of passwords that just contain basic ascii characters.

check\pass\nil\user(module) deprecated

Checks that the check_pass/3 function returns an error when no user is found.

check\pass\returns\error(module, password) deprecated

Checks that the check_pass/3 function returns an error for incorrect passwords.

check\pass\returns\user(module, password) deprecated

Checks that the check_pass/3 function returns the user for correct passwords.

correct\password\true(module, password)

Checks that the verify_pass/2 function returns true for correct password.

non\ascii\passwords()

List of passwords that contain non-ascii characters.

wrong\password\false(module, password)

Checks that the verify_pass/2 function returns false for incorrect passwords.

[](#functions)Functions

Link to this function

add\hash\creates\_map(module, password)

View Source

This function is deprecated. This function will be removed in the next major version..

Checks that the addhash/2 function creates a map with the passwordhash set.

Link to this function

ascii\_passwords()

View Source

List of passwords that just contain basic ascii characters.

Link to this function

check\pass\nil\_user(module)

View Source

This function is deprecated. This function will be removed in the next major version..

Checks that the check_pass/3 function returns an error when no user is found.

Link to this function

check\pass\returns\_error(module, password)

View Source

This function is deprecated. This function will be removed in the next major version..

Checks that the check_pass/3 function returns an error for incorrect passwords.

Link to this function

check\pass\returns\_user(module, password)

View Source

This function is deprecated. This function will be removed in the next major version..

Checks that the check_pass/3 function returns the user for correct passwords.

Link to this function

correct\password\true(module, password)

View Source

Checks that the verify_pass/2 function returns true for correct password.

Link to this function

non\ascii\passwords()

View Source

List of passwords that contain non-ascii characters.

Link to this function

wrong\password\false(module, password)

View Source

Checks that the verify_pass/2 function returns false for incorrect passwords.

Hex Package Hex Preview Search HexDocs Download ePub version

Built using ExDoc (v0.34.2) for the Elixir programming language
