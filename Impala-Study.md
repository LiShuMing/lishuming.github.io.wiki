
## Query Executioin

#### BlockingJoinNode


BlockingJoinNode
-  an integrated join build, where the JoinBuilder is owned by the BlockingJoinNode
- a separate join build, where the JoinBuilder is owned by a separate build fragment co-located in the same Impala daemon, and the join node synchronizes with the builder to access build-side data structures

- Open阶段
- ProcessBuildInputAndOpenProbe
- 对左孩子（inner side）进行
- ProcessBuildInputAsync
  - SendBuildInputToSink
    - 一直调用hild(1)->GetNext直到eos：将输出的record_batch，调用JoinBuilder->Send方法
    - 结束的时候调用JoinBuilder->FlushFinal
JoinBuilder


hash-table
- a vector of buckets
	- index: hash mod
	- value: 
		- 指向slot（tuple-stream）的指针
		- linked list的


```
Probe
输入：
- buckets: hash表内的bucket数组
- hash_array: data的hash值（有cache)
- num_buckets： bucket数量
- ht_ctx: 
- hash
- found
- bd

template <bool INCLUSIVE_EQUALITY, bool COMPARE_ROW, HashTable::BucketType TYPE>
inline int64_t HashTable::Probe(Bucket* buckets, uint32_t* hash_array,
    int64_t num_buckets, HashTableCtx* __restrict__ ht_ctx, uint32_t hash, bool* found,
    BucketData* bd) {
  DCHECK(ht_ctx != nullptr);
  DCHECK(buckets != nullptr);
  DCHECK_GT(num_buckets, 0);
  *found = false;
  ++ht_ctx->num_probes_;
  int64_t bucket_idx = hash & (num_buckets - 1);

  // In case of linear probing it counts the total number of steps for statistics and
  // for knowing when to exit the loop (e.g. by capping the total travel length). In case
  // of quadratic probing it is also used for calculating the length of the next jump.
  int64_t step = 0;
  do {
    Bucket* bucket = &buckets[bucket_idx];
    if (LIKELY(!bucket->IsFilled())) return bucket_idx;
    if (hash == hash_array[bucket_idx]) {
      if (COMPARE_ROW
          && ht_ctx->Equals<INCLUSIVE_EQUALITY>(
                 GetRow<TYPE>(bucket, ht_ctx->scratch_row_, bd))) {
        *found = true;
        return bucket_idx;
      }
      // Row equality failed, or not performed. This is a hash collision. Continue
      // searching.
      ++ht_ctx->num_hash_collisions_;
    }
    // Move to the next bucket.
    ++step;
    if (quadratic_probing()) {
      // The i-th probe location is idx = (hash + (step * (step + 1)) / 2) mod
      // num_buckets. This gives num_buckets unique idxs (between 0 and N-1) when
      // num_buckets is a power of 2.
      bucket_idx = (bucket_idx + step) & (num_buckets - 1);
    } else {
      // Linear probing
      bucket_idx = (bucket_idx + 1) & (num_buckets - 1);
    }
  } while (LIKELY(step < num_buckets));

  ht_ctx->travel_length_ += step;

  DCHECK_EQ(num_filled_buckets_, num_buckets)
      << "Probing of a non-full table "
      << "failed: " << quadratic_probing() << " " << hash;
  return Iterator::BUCKET_NOT_FOUND;
}
```
## Release Note
### 4.1
- https://impala.apache.org/docs/release-notes-4.1.html