## Simulações

### Square Root

```
    PROCESS
	BEGIN
		-- inicializa a entrada
		x_signal <= "00010000";

		-- inicializa tudo com zero 
		sel_signal <= '0';
		clk_signal <= '0';
		enable_signal <= '0';
        	WAIT FOR 1 ns;

		--clk zero
		--habilita seletor dos muxs
		--habilita escrita nos regs
		sel_signal <= '1';
		enable_signal <= '1';	
        	WAIT FOR 1 ns;

		--enable habilitado
		--regs recebem o primeiro valor
		clk_signal <= '1';	
        	WAIT FOR 1 ns;

		--desabilita seletor do mux
		sel_signal <= '0';
		clk_signal <= '0';	
        	WAIT FOR 1 ns;

		clk_signal <= '1';	
        	WAIT FOR 1 ns;

		clk_signal <= '0';	
        	WAIT FOR 1 ns;

		clk_signal <= '1';	
        	WAIT FOR 1 ns;

		clk_signal <= '0';	
        	WAIT FOR 1 ns;

		clk_signal <= '1';	
        	WAIT FOR 1 ns;

		clk_signal <= '0';	
        	WAIT FOR 1 ns;

		clk_signal <= '1';	
        	WAIT FOR 1 ns;

		clk_signal <= '0';	
        	WAIT FOR 1 ns;

		clk_signal <= '1';	
        	WAIT FOR 1 ns;
		
        	WAIT;

    END PROCESS;
```
![](https://github.com/laviniameds/vhdl-workspace/blob/master/square_root/visual/simulacoes_modelsim/square_root.png)

### Reg 8

```
PROCESS BEGIN

        data_in_signal <= "00000000";
        clk_signal <= '0';
	      enable_signal <= '1';
        WAIT FOR 1 ns;

        data_in_signal <= "00000011";
        clk_signal <= '0';
        WAIT FOR 1 ns;

        clk_signal <= '1';
        WAIT FOR 1 ns;

        data_in_signal <= "00100000";
        clk_signal <= '0';
        WAIT FOR 1 ns;

        clk_signal <= '1';
        WAIT FOR 1 ns;

        clk_signal <= '0';
        WAIT FOR 1 ns;

        WAIT;

END PROCESS;    
```
![](https://github.com/laviniameds/vhdl-workspace/raw/master/square_root/visual/simulacoes_modelsim/reg8.png)
