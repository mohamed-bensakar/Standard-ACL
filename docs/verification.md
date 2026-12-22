# Verification Guide

Run these checks in order.

## 1. Test the allowed hosts

On **PC0** and then on **PC2**, open **Desktop > Command Prompt**:

```text
C:\> ping 192.168.2.100
```

Replies mean the packets pass the access list and reach Server0.

## 2. Test the blocked host

On **PC1**:

```text
C:\> ping 192.168.2.100
```

The ping fails, because the packets of PC1 are dropped when they enter Router0.

## 3. Read the match counters

On **Router0**:

```text
R1# show access-lists
```

Expected output, with the counters rising as you test:

```text
Standard IP access list 1
    10 deny   host 192.168.1.20 (n match(es))
    20 permit any (n match(es))
```

## 4. Check where the list is applied

```text
R1# show ip interface gigabitethernet0/0
```

The output contains `Inbound access list is 1`.

## 5. Check the configuration lines

```text
R1# show running-config | include access
```

You should see the `access-list 1` lines and the `ip access-group 1 in` line.
