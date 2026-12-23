



module apb_bms_controller (
    input  logic        PCLK,
    input  logic        PRESETn,

    // APB interface
    input  logic        PSEL,
    input  logic        PENABLE,
    input  logic        PWRITE,
    input  logic [7:0]  PADDR,
    input  logic [31:0] PWDATA,

    output logic [31:0] PRDATA,
    output logic        PREADY,
    output logic        PSLVERR,

    // Battery sensor inputs
    input  logic [15:0] voltage_in,
    input  logic [15:0] current_in,
    input  logic [15:0] temperature_in,

    // Fault outputs
    output logic        interrupt,
    output logic [3:0]  fault_status
);

    // Register addresses
    localparam ADDR_VOLTAGE = 8'h00;
    localparam ADDR_CURRENT = 8'h04;
    localparam ADDR_TEMP    = 8'h08;
    localparam ADDR_OV      = 8'h0C;
    localparam ADDR_UV      = 8'h10;
    localparam ADDR_OC      = 8'h14;
    localparam ADDR_OT      = 8'h18;
    localparam ADDR_STATUS  = 8'h1C;

    // Measurement registers
    logic [15:0] voltage_reg;
    logic [15:0] current_reg;
    logic [15:0] temperature_reg;

    // Programmable threshold registers
    logic [15:0] ov_threshold;
    logic [15:0] uv_threshold;
    logic [15:0] oc_threshold;
    logic [15:0] ot_threshold;

    // Fault detection signals
    logic [3:0] fault_detect;

    // Sensor valid flag
    logic sensor_valid;

    // FSM states
    typedef enum logic {
        NORMAL = 1'b0,
        FAULT  = 1'b1
    } state_t;

    state_t current_state, next_state;

    // APB access condition
    wire apb_access = PSEL && PENABLE;

    // APB ready
    always_comb begin
        PREADY = 1'b1;
    end

    // APB read and write address decoding
    always_comb begin

        PRDATA = 32'd0;
        PSLVERR = 1'b0;

        if (PSEL && !PWRITE) begin

            case (PADDR)

                ADDR_VOLTAGE:
                    PRDATA = {16'd0, voltage_reg};

                ADDR_CURRENT:
                    PRDATA = {16'd0, current_reg};

                ADDR_TEMP:
                    PRDATA = {16'd0, temperature_reg};

                ADDR_OV:
                    PRDATA = {16'd0, ov_threshold};

                ADDR_UV:
                    PRDATA = {16'd0, uv_threshold};

                ADDR_OC:
                    PRDATA = {16'd0, oc_threshold};

                ADDR_OT:
                    PRDATA = {16'd0, ot_threshold};

                ADDR_STATUS:
                    PRDATA = {28'd0, fault_status};

                default: begin
                    PRDATA = 32'd0;
                    PSLVERR = 1'b1;
                end

            endcase

        end

        else if (PSEL && PWRITE) begin

            case (PADDR)

                ADDR_OV, ADDR_UV,
                ADDR_OC, ADDR_OT,
                ADDR_STATUS: PSLVERR = 1'b0;

                ADDR_VOLTAGE,
                ADDR_CURRENT,
                ADDR_TEMP: PSLVERR = 1'b1;

                default: PSLVERR = 1'b1;

            endcase

        end

    end

    // Sensor measurement registers
    always_ff @(posedge PCLK or negedge PRESETn) begin

        if (!PRESETn) begin

            voltage_reg     <= 16'd0;
            current_reg     <= 16'd0;
            temperature_reg <= 16'd0;

        end

        else begin

            voltage_reg     <= voltage_in;
            current_reg     <= current_in;
            temperature_reg <= temperature_in;

        end

    end

    // Sensor valid control
    always_ff @(posedge PCLK or negedge PRESETn) begin

        if (!PRESETn)
            sensor_valid <= 1'b0;

        else
            sensor_valid <= 1'b1;

    end

    // APB programmable threshold register bank
    always_ff @(posedge PCLK or negedge PRESETn) begin

        if (!PRESETn) begin

            ov_threshold <= 16'd14000;
            uv_threshold <= 16'd10000;
            oc_threshold <= 16'd2000;
            ot_threshold <= 16'd600;

        end

        else if (apb_access && PREADY && PWRITE && !PSLVERR) begin

            case (PADDR)

                ADDR_OV:
                    ov_threshold <= PWDATA[15:0];

                ADDR_UV:
                    uv_threshold <= PWDATA[15:0];

                ADDR_OC:
                    oc_threshold <= PWDATA[15:0];

                ADDR_OT:
                    ot_threshold <= PWDATA[15:0];

                default: ;

            endcase

        end

    end

    // Threshold detection
    always_comb begin

        fault_detect = 4'b0000;

        if (sensor_valid) begin

            fault_detect[3] = (voltage_reg > ov_threshold);
            fault_detect[2] = (voltage_reg < uv_threshold);
            fault_detect[1] = (current_reg > oc_threshold);
            fault_detect[0] = (temperature_reg > ot_threshold);

        end

    end

    // FSM next-state logic
    always_comb begin

        next_state = current_state;

        case (current_state)

            NORMAL: begin

                if (|fault_detect)
                    next_state = FAULT;

            end

            FAULT: begin

                if (!(|fault_detect))
                    next_state = NORMAL;

            end

            default:
                next_state = NORMAL;

        endcase

    end

    // FSM state register
    always_ff @(posedge PCLK or negedge PRESETn) begin

        if (!PRESETn)
            current_state <= NORMAL;

        else
            current_state <= next_state;

    end

    // Sticky fault status with write-one-to-clear
    always_ff @(posedge PCLK or negedge PRESETn) begin

        if (!PRESETn)

            fault_status <= 4'b0000;

        else begin

            fault_status <= fault_status | fault_detect;

            if (apb_access && PREADY && PWRITE &&
                PADDR == ADDR_STATUS) begin

                fault_status <=
                    (fault_status | fault_detect) &
                    ~PWDATA[3:0];

            end

        end

    end

    // Interrupt generation
    always_comb begin

        interrupt = |fault_status;

    end

endmodule
