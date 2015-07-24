# Default Metrics
* cpu.cpu<#>.guest
* cpu.cpu<#>.guest_nice
* cpu.cpu<#>.idle
* cpu.cpu<#>.iowait
* cpu.cpu<#>.irq
* cpu.cpu<#>.nice
* cpu.cpu<#>.softirq
* cpu.cpu<#>.steal
* cpu.cpu<#>.system
* cpu.cpu<#>.user
* cpu.total.guest
* cpu.total.guest_nice
* cpu.total.idle
* cpu.total.iowait
* cpu.total.irq
* cpu.total.nice
* cpu.total.softirq
* cpu.total.steal
* cpu.total.system
* cpu.total.user
* diskspace.<file system>.byte_avail
* diskspace.<file system>.byte_free
* diskspace.<file system>.byte_percentfree
* diskspace.<file system>.byte_used
* diskspace.<file system>.inodes_avail
* diskspace.<file system>.inodes_free
* diskspace.<file system>.inodes_percentfree
* diskspace.<file system>.inodes_used
* iostat.<disk device>.average_queue_length
* iostat.<disk device>.average_request_size_byte
* iostat.<disk device>.await
* iostat.<disk device>.concurrent_io
* iostat.<disk device>.io
* iostat.<disk device>.io_in_progress
* iostat.<disk device>.io_milliseconds
* iostat.<disk device>.io_milliseconds_weighted
* iostat.<disk device>.iops
* iostat.<disk device>.read_await
* iostat.<disk device>.read_byte_per_second
* iostat.<disk device>.read_requests_merged_per_second
* iostat.<disk device>.reads
* iostat.<disk device>.reads_byte
* iostat.<disk device>.reads_merged
* iostat.<disk device>.reads_milliseconds
* iostat.<disk device>.reads_per_second
* iostat.<disk device>.service_time
* iostat.<disk device>.util_percentage
* iostat.<disk device>.write_await
* iostat.<disk device>.write_byte_per_second
* iostat.<disk device>.write_requests_merged_per_second
* iostat.<disk device>.writes
* iostat.<disk device>.writes_byte
* iostat.<disk device>.writes_merged
* iostat.<disk device>.writes_milliseconds
* iostat.<disk device>.writes_per_second
* loadavg.01
* loadavg.05
* loadavg.15
* loadavg.processes_running
* loadavg.processes_total
* memory.Active
* memory.Buffers
* memory.Cached
* memory.Committed_AS
* memory.Dirty
* memory.Inactive
* memory.MemAvailable
* memory.MemFree
* memory.MemTotal
* memory.Shmem
* memory.SwapCached
* memory.SwapFree
* memory.SwapTotal
* memory.VmallocChunk
* memory.VmallocTotal
* memory.VmallocUsed
* network.eth<#>.rx_bit
* network.eth<#>.rx_byte
* network.eth<#>.rx_compressed
* network.eth<#>.rx_drop
* network.eth<#>.rx_errors
* network.eth<#>.rx_fifo
* network.eth<#>.rx_frame
* network.eth<#>.rx_multicast
* network.eth<#>.rx_packets
* network.eth<#>.tx_bit
* network.eth<#>.tx_byte
* network.eth<#>.tx_compressed
* network.eth<#>.tx_drop
* network.eth<#>.tx_errors
* network.eth<#>.tx_fifo
* network.eth<#>.tx_frame
* network.eth<#>.tx_multicast
* network.eth<#>.tx_packets
* vmstat.pgpgin
* vmstat.pgpgout
* vmstat.pswpin
* vmstat.pswpout


# PostgreSQL Metrics
* postgres.database.<database name>.blks_hit
* postgres.database.<database name>.blks_read
* postgres.database.<database name>.connections
* postgres.database.<database name>.numbackends
* postgres.database.<database name>.size
* postgres.database.<database name>.tup_deleted
* postgres.database.<database name>.tup_fetched
* postgres.database.<database name>.tup_inserted
* postgres.database.<database name>.tup_returned
* postgres.database.<database name>.tup_updated
* postgres.database.<database name>.xact_commit
* postgres.database.<database name>.xact_rollback
* postgres.database.postgres.connections
