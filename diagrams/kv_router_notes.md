# how does the kv router know when to send request to a prefill worker and when to a decode worker?
key file: lib/llm/src/kv_router/scheduler.rs
  The routing decision is more nuanced and elegant than a simple flag check. Here’s the step-by-step breakdown of how the KV router makes its decision:

   1. The Cost Function (Logit): The DefaultWorkerSelector at the heart of the KV router doesn't directly look for a "prefill" or "decode" label. Instead, it uses a cost function to calculate a
      "logit" score for each available worker. The worker with the lowest logit is chosen.

   2. The Logit Formula: The formula is key: logit = (overlap_score_weight * potential_prefill_blocks) + decode_blocks.
       * potential_prefill_blocks: This is the crucial part. It represents the number of new tokens that need to be processed for a request.
       * decode_blocks: This represents the current decode workload of the worker.

   3. Routing in Practice:
       * When a new request arrives:
           * Since there's no existing KV cache for this request, the potential_prefill_blocks value is high for all workers.
           * The deciding factor becomes the decode_blocks value.
           * Dedicated prefill workers have a very low (or zero) decode workload. Therefore, they will have the lowest logit score and be selected for the job.
       * When a continuation (decode) request arrives:
           * The worker that handled the initial prefill now has the KV cache for that sequence.
           * For this worker, the potential_prefill_blocks value is now very low (or zero) because the tokens are already cached.
           * This results in a significantly lower logit score compared to all other workers, ensuring the request is routed back to the correct worker for efficient decoding.

  In essence, the system uses this dynamic cost function to implicitly distinguish between prefill and decode tasks. It's a flexible approach that automatically routes requests based on worker
  availability and KV cache status, rather than relying on hardcoded roles.