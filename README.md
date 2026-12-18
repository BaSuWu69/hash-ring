# Hash Ring: Consistent Hashing, Visualized

**Live demo → https://basuwu69.github.io/hash-ring/**

An interactive visualizer for **consistent hashing**, the technique behind Amazon Dynamo, Apache Cassandra, Memcached clients and many CDNs and load balancers. Add and remove servers, tune virtual nodes, and see exactly which keys move. Every change is compared side by side with naive `hash(key) mod N` sharding.

## What you can do

- **Add or remove servers** (up to 8) and watch the ring re-partition. Moved keys pulse.
- **Compare with mod N**: each change reports the percentage of keys that moved under the ring and under `hash mod N`, next to the theory (`1/N` vs `1 − 1/N`).
- **Tune virtual nodes** from 1 to 200 per server and watch the load spread shrink in the per-server bars, max/avg ratio and standard deviation.
- **Look up any key**: type `user:42` (or click a dot) to see its hash, the clockwise walk, and the virtual node that owns it.
- **Hover** any key, virtual node or arc for details. The **Moved keys** view greys out everything that stayed put.

## Things to try

1. Set virtual nodes to **1**. The load is wildly uneven, often 2–3× the average on one server.
2. Drag it to **100+**. Every server settles near its fair share.
3. Add a 5th server. The ring moves about 20% of keys, while mod N moves about 80%.
4. Remove a server. Only its keys move, to the next servers clockwise.

## How it works

| Piece | Implementation |
|---|---|
| Hash function | 32-bit FNV-1a with the MurmurHash3 finalizer (`fmix32`) for avalanche |
| Ring | sorted array of `{position, server}` for every virtual node (`name#i`) |
| Lookup | binary search for the first virtual node ≥ `hash(key)`, wrapping at 2³², **O(log V)** |
| Rebalance stats | owner map before vs after each change, for both the ring and mod N |
| Rendering | HTML canvas (HiDPI-aware), no framework, no build step |

```js
function lookup(h) {                 // first vnode clockwise from h
  let lo = 0, hi = ring.length;
  while (lo < hi) {
    const mid = (lo + hi) >> 1;
    if (ring[mid].h < h) lo = mid + 1; else hi = mid;
  }
  return ring[lo === ring.length ? 0 : lo];   // wrap around
}
```

### Why only ~1/N of keys move

A key belongs to the first server clockwise from its hash. Adding server *S* only changes ownership for keys on the arcs that now end at one of *S*'s virtual nodes, which is about 1/N of the ring. With `mod N`, changing N changes `h mod N` for almost every `h`, so nearly all keys get a new server.

### Why virtual nodes

With one point per server, arc lengths follow a roughly exponential distribution, so some servers own much more of the ring than others. Placing each server at *V* points makes its share a sum of *V* arcs, and the relative spread shrinks roughly as `1/√V`.

## Run locally

It's a single static file:

```bash
git clone https://github.com/BaSuWu69/hash-ring
cd hash-ring
python3 -m http.server 8000   # then open http://localhost:8000
```

## Tech

Vanilla JavaScript, Canvas 2D, CSS grid. No dependencies, no build.
