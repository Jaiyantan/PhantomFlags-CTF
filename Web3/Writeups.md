## ROOT-TOOR

The block number of a blockchain is given :-  921259
The transaction id :- ab02330b8de0e1d44e5e4b90b349268070fc3f172f9d5dce307a1b66d7562e53

The goal is , as mentioned in the description, is to find the merkle root of the block if the given transaction never happened.

By looking into any blockchain trackers like bitscan.org , 

The merkle root can be manually calculated or can be calculated with a script like :-

```
# solve.py
import requests, hashlib, binascii

BLOCK_HASH = '0000000000000000000107427f3d49d7699cef55b7a3705561f1d031998b473a'
TXID_TO_REMOVE = 'fd98e5368090d9b3eba3eff06c1871775982ead3fe781f1d7d09a165addd8f58'

# Step 1: Get all TXIDs in the block
URL = f'https://blockstream.info/api/block/{BLOCK_HASH}/txids'
txids = requests.get(URL).json()

print(f'Length before: {len(txids)}')
txids.remove(TXID_TO_REMOVE)
print(f'Length after: {len(txids)}')

# Step 2: Double SHA256 hashing function with Bitcoin endianness
def hashIt(a, b):
    a = binascii.unhexlify(a)[::-1]
    b = binascii.unhexlify(b)[::-1]
    h = hashlib.sha256(a + b).digest()
    h = hashlib.sha256(h).digest()
    return binascii.hexlify(h[::-1]).decode()

# Step 3: Recursively compute Merkle root
def merkle_root(txids):
    if len(txids) == 1:
        return txids[0]
    new_level = []
    for i in range(0, len(txids)-1, 2):
        new_level.append(hashIt(txids[i], txids[i+1]))
    if len(txids) % 2 == 1:
        new_level.append(hashIt(txids[-1], txids[-1]))
    return merkle_root(new_level)

# Step 4: Compute root and print
new_root = merkle_root(txids)
print(f'New Merkle Root: {new_root}')
print(f'Flag: HC{{{new_root}}}')

```

Flag :-

```
ts_cyber{9982c9cb3bf6194e50e51e996a4f16c505042e05dd40e52a5f80f8dbef915a85}
```