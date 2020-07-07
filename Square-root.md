## Simulações

### Square Root

#### [Código](https://github.com/laviniameds/vhdl-workspace/blob/master/square_root/square_root.vhdl)

```
	-- output reg
    	SIGNAL s_regr, s_regd, s_regs : std_logic_vector(7 downto 0);
	-- output mux
	SIGNAL s_muxr, s_muxd, s_muxs : std_logic_vector(7 downto 0);
	-- output comp 
	SIGNAL s_comp_equal, s_comp_less, s_comp_greater : std_logic;
	--output add
	SIGNAL s_addr1, s_addd2, s_addd1, s_addsd1 : std_logic_vector(7 downto 0);
	-- constants
	constant const1 : std_logic_vector(7 downto 0) := "00000001";
	constant const2 : std_logic_vector(7 downto 0) := "00000010";
	constant const4 : std_logic_vector(7 downto 0) := "00000100";
	
BEGIN
	MUX_R : MUX2TO1 PORT MAP(s_addr1, const1, sel, s_muxr); --mux to reg r
	MUX_D : MUX2TO1 PORT MAP(s_addd2, const2, sel, s_muxd); --mux to reg d
	MUX_S : MUX2TO1 PORT MAP(s_addsd1, const4, sel, s_muxs); --mux to reg s

	REG_R : REG8 PORT MAP(s_muxr, clk, enable, s_regr); --reg r
	REG_D : REG8 PORT MAP(s_muxd, clk, enable, s_regd); --reg d
	REG_S : REG8 PORT MAP(s_muxs, clk, enable, s_regs); --reg s

	ADD_R1 : FA8 PORT MAP(s_regr, const1, s_addr1); --add r+1
	ADD_D2 : FA8 PORT MAP(s_regd, const2, s_addd2); --add d+2
	ADD_D1 : FA8 PORT MAP(s_addd2, const1, s_addd1); --add d+1
	ADD_SD1 : FA8 PORT MAP(s_regs, s_addd1, s_addsd1); --add s+d+1

	-- comparator (s > x)
	COMP : COMPARATOR8 PORT MAP(x, s_regs, s_comp_equal, s_comp_less, s_comp_greater);  	
	
	r <= s_regr;
```

#### [Simulação](https://github.com/laviniameds/vhdl-workspace/blob/master/square_root/square_root_tb.vhdl)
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

#### [Código](https://github.com/laviniameds/vhdl-workspace/blob/master/square_root/reg8.vhdl)

```
begin
	process(clk)
	begin
    		if(rising_edge(clk)) then
			if(enable = '1') then
				data_out <= data_in;
			end if;
		end if;
	end process;	

```

#### [Simulação](https://github.com/laviniameds/vhdl-workspace/blob/master/square_root/reg8_tb.vhdl)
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
