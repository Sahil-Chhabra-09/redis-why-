# Principles redis currently works on:

## Redis 6

"Keep the dataset single-threaded so every command stays atomic and predictable, and let threads handle everything around the edges"

Network → (I/O threads) → Input buffer → (Main thread) → Data structures → Output buffer → (I/O threads) → Network.

## Redis on Flash

RAM holds the map.
SSD holds the treasure.

RAM layer:
– Key pointers
– Object metadata (types, sizes, flags)
– Frequently accessed small values
– Pointers into the SSD layer

SSD layer:
– Cold or large values
– Serialized chunks of Redis objects
– Structures designed for large sequential reads, not random disk seeks

Performance lands somewhere between “pure RAM” and “pure SSD database,”

## Different from kafka

Redis is about ephemeral state.
Kafka is about durable streams.
