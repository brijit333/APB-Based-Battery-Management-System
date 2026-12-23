
`timescale 1ns/1ps

module tb_apb_bms_controller;

    logic PCLK;
    logic PRESETn;

    logic PSEL;
    logic PENABLE;
    logic PWRITE;

    logic [7:0] PADDR;
    logic [31:0] PWDATA;

    wire [31:0] PRDATA;
    wire PREADY;
    wire PSLVERR;

    logic [15:0] voltage_in;
    logic [15:0] current_in;
    logic [15:0] temperature_in;

    wire interrupt;
    wire [3:0] fault_status;

    integer pass_count;
    integer fail_count;

    logic [31:0] read_data;

    // DUT
    apb_bms_controller DUT (
        .PCLK(PCLK),
        .PRESETn(PRESETn),

        .PSEL(PSEL),
        .PENABLE(PENABLE),
        .PWRITE(PWRITE),
        .PADDR(PADDR),
        .PWDATA(PWDATA),

        .PRDATA(PRDATA),
        .PREADY(PREADY),
        .PSLVERR(PSLVERR),

        .voltage_in(voltage_in),
        .current_in(current_in),
        .temperature_in(temperature_in),

        .interrupt(interrupt),
        .fault_status(fault_status)
    );

    // Clock generation
    initial begin
        PCLK = 0;
        forever #5 PCLK = ~PCLK;
    end

    // APB write task
    task automatic apb_write(
        input logic [7:0] address,
        input logic [31:0] data
    );
        begin

            @(negedge PCLK);

            PSEL = 1;
            PENABLE = 0;
            PWRITE = 1;
            PADDR = address;
            PWDATA = data;

            @(negedge PCLK);

            PENABLE = 1;

            @(posedge PCLK);
            #1;

            if (PSLVERR) begin
                $display("WRITE ERROR: Address=%h", address);
                fail_count = fail_count + 1;
            end

            @(negedge PCLK);

            PSEL = 0;
            PENABLE = 0;
            PWRITE = 0;

        end
    endtask

    // APB read task
    task automatic apb_read(
        input logic [7:0] address,
        output logic [31:0] data
    );
        begin

            @(negedge PCLK);

            PSEL = 1;
            PENABLE = 0;
            PWRITE = 0;
            PADDR = address;

            @(negedge PCLK);

            PENABLE = 1;

            #1;
            data = PRDATA;

            @(posedge PCLK);

            @(negedge PCLK);

            PSEL = 0;
            PENABLE = 0;

        end
    endtask

    // Check task
    task automatic check_value(
        input logic [31:0] actual,
        input logic [31:0] expected,
        input string test_name
    );
        begin

            if (actual === expected) begin

                $display("PASS: %s", test_name);
                pass_count = pass_count + 1;

            end

            else begin

                $display("FAIL: %s Expected=%h Actual=%h",
                         test_name, expected, actual);

                fail_count = fail_count + 1;

            end

        end
    endtask

    // Functional coverage
    covergroup bms_coverage @(posedge PCLK);

        coverpoint DUT.current_state {
            bins normal = {1'b0};
            bins fault  = {1'b1};
        }

        coverpoint fault_status[3:0] {
            bins no_fault = {4'b0000};
            bins ov       = {4'b1000};
            bins uv       = {4'b0100};
            bins oc       = {4'b0010};
            bins ot       = {4'b0001};
        }

        coverpoint PWRITE {
            bins read_op  = {0};
            bins write_op = {1};
        }

        coverpoint PSEL {
            bins selected = {1};
            bins idle     = {0};
        }

    endgroup

    bms_coverage cov = new();

    // APB READY assertion
    property p_apb_ready;
        @(posedge PCLK)
        disable iff (!PRESETn)
        PSEL && PENABLE |-> PREADY;
    endproperty

    assert property (p_apb_ready)
        else $error("APB READY assertion failed");

    // Interrupt assertion
    property p_interrupt;
        @(posedge PCLK)
        disable iff (!PRESETn)
        (|fault_status) |-> interrupt;
    endproperty

    assert property (p_interrupt)
        else $error("Interrupt assertion failed");

    // Main test sequence
    initial begin

        pass_count = 0;
        fail_count = 0;

        PSEL = 0;
        PENABLE = 0;
        PWRITE = 0;
        PADDR = 0;
        PWDATA = 0;

        voltage_in = 0;
        current_in = 0;
        temperature_in = 0;

        PRESETn = 0;

        repeat (3) @(negedge PCLK);
        PRESETn = 1;

        // TEST 1: Normal battery
        voltage_in = 16'd12000;
        current_in = 16'd500;
        temperature_in = 16'd300;

        repeat (2) @(negedge PCLK);

        check_value(interrupt, 0,
                    "TEST 1: Normal battery");

        // TEST 2: Voltage register read
        apb_read(8'h00, read_data);

        check_value(read_data, 32'd12000,
                    "TEST 2: Voltage register read");

        // TEST 3: Current register read
        apb_read(8'h04, read_data);

        check_value(read_data, 32'd500,
                    "TEST 3: Current register read");

        // TEST 4: Temperature register read
        apb_read(8'h08, read_data);

        check_value(read_data, 32'd300,
                    "TEST 4: Temperature register read");

        // TEST 5: OV threshold write/read
        apb_write(8'h0C, 32'd13000);

        apb_read(8'h0C, read_data);

        check_value(read_data, 32'd13000,
                    "TEST 5: OV threshold write/read");

        // TEST 6: Overvoltage detection
        voltage_in = 16'd15000;

        repeat (2) @(negedge PCLK);

        check_value(fault_status[3], 1,
                    "TEST 6: Overvoltage detection");

        // TEST 7: Overvoltage interrupt
        check_value(interrupt, 1,
                    "TEST 7: Overvoltage interrupt");

        // TEST 8: Overvoltage fault clear
        voltage_in = 16'd12000;

        repeat (2) @(negedge PCLK);

        apb_write(8'h1C, 32'h00000008);

        check_value(fault_status[3], 0,
                    "TEST 8: Overvoltage fault clear");

        // TEST 9: Undervoltage detection
        voltage_in = 16'd9000;

        repeat (2) @(negedge PCLK);

        check_value(fault_status[2], 1,
                    "TEST 9: Undervoltage detection");

        // TEST 10: Overcurrent detection
        voltage_in = 16'd12000;
        current_in = 16'd2500;

        repeat (2) @(negedge PCLK);

        check_value(fault_status[1], 1,
                    "TEST 10: Overcurrent detection");

        // TEST 11: Overtemperature detection
        current_in = 16'd500;
        temperature_in = 16'd700;

        repeat (2) @(negedge PCLK);

        check_value(fault_status[0], 1,
                    "TEST 11: Overtemperature detection");

        // Final verification report
        $display("");
        $display("========================================");
        $display("        BMS VERIFICATION REPORT");
        $display("========================================");

        $display("TOTAL TESTS = 11");
        $display("PASS COUNT  = %0d", pass_count);
        $display("FAIL COUNT  = %0d", fail_count);

        $display("----------------------------------------");

        if (fail_count == 0)
            $display("RESULT: ALL TESTS PASSED");
        else
            $display("RESULT: VERIFICATION FAILED");

        $display("========================================");

        $finish;

    end

endmodule
