# learnfpga_spi_slave_v1.1_verilog
As a companion slave module for SPI Master v1.1, this device uses internal registers for temporary storage. It can write 8-bit data from the Master to an arbitrary address. Upon a read request, it fetches the data from the specified address and sends it back over the MISO line.
