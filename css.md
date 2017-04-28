`@charset "UTF-8";

@import "~modules/breakpoints";
@import "~modules/variables";

simulation {
    height: 100%;
    width: 100%;

    .simulation-charts {
        flex-grow: 1;
    }

    .line-chart-simulation-wrapper {
        padding-top: $simulation-component-padding-top;
        padding-bottom: 10px;
        padding-left: 15px;
        display: flex;
        flex-direction: column;
        height: 100%;

        @include breakpoint-xs {
            padding-left: 0;
            padding-top: 20px;

        }

        .error, .loader-container {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translateX(-50%) translateY(-50%);
        }
    }

    .tooltip-container {
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        pointer-events: none;
    }

    // "Tooltip" innerhalb des Graphen
    .tooltip-container-text {
        display: flex;
        flex-direction: column;
        position: absolute;
        pointer-events: none;
        top: 40%;
        left: 6%;
        z-index: 20;

        @include breakpoint-xs {
            top: 35%;
            left: 5%;

            h2 {
                line-height: 20px;
            }
        }

        &.low {
            top: 60%;

            @include breakpoint-xs {
                top: 52%;
            }
        }

        small {
            font-size: $font-size-normal;
            line-height: 18px;

            @include breakpoint-xs {
                font-size: $font-size-micro;
            }
        }
    }

    .nv-highlight-passive-area {
        fill-opacity: 0.3;
        fill: $color-white;

        &.smooth {
            transition: x 1.5s, width 1.5s;
        }
    }

    .nv-highlight-point {
        stroke: #fff;
        stroke-width: 3;
        fill: $simulation-component-nv-highlight-point-fill;

        &.smooth {
            transition: cx 1.5s, cy 1.5s;
        }
    }

    text {
        fill: $body-color;
    }

    g.expected-return-range {
        fill: $simulation-component-expected-return-range-background-color;
        stroke: $simulation-component-expected-return-range-border-color;
    }

    g.highest-return-range {
        fill: $simulation-component-highest-return-range-background-color;
        stroke: $simulation-component-highest-return-range-border-color;
    }

    g.lowest-return-range {
        fill: $simulation-component-lowest-return-range-background-color;
        stroke: $simulation-component-lowest-return-range-border-color;
    }

    g.invested-amount {
        stroke: $simulation-component-invested-amount-border-color;
    }

    g.expected-return {
        stroke: $simulation-component-expected-return-border-color;
    }

    // nv3d styles
    //
    //

    // grid
    .nvd3 {
        @include breakpoint-md-up {
            text {
                transform: translateX(15px);
            }
        }

        .nv-y {
            text {
                text-anchor: end !important;
                transform: translateX(65px);

                @include breakpoint-xs {
                    transform: translateX(20px);
                }
            }

            line {
                stroke: rgba(255, 255, 255, 0.2);
                stroke-dasharray: 2, 2;
            }

            path.domain {
                visibility: hidden;
            }
        }

        .nv-x {

            // scss-lint:disable SelectorFormat
            .nv-axisMin-x {
                > text {
                    @include breakpoint-xs {
                        transform: translateX(30px);
                    }
                }
            }

            .nv-axisMax-x {
                > text {
                    @include breakpoint-xs {
                        transform: translateX(-20px);
                    }
                }
            }
            // scss-lint:enable SelectorFormat

            .tick {
                @include breakpoint-xs {
                    > text {
                        visibility: hidden;
                    }
                }

                > line {
                    visibility: hidden;
                }
            }

            path.domain {
                stroke-width: 2;
                stroke: $simulation-component-chart-axis-color;
                stroke-opacity: 1 !important;
            }
        }
    }

    // festehende Linien, welche das Fadenkreuz konstituieren
    path.nv-goal-lines {

        stroke: $color-red;

        &.nv-goal-lines-success {
            stroke: $simulation-component-nv-goal-lines-stroke-color;
        }
    }

    // feststehender "success" Punkt im Zentrum des Fadenkreuzes
    circle.nv-goal-points {
        stroke: $color-red;
        fill: lighten($color-red, 30%);
        stroke-width: 3;

        &.nv-goal-points-success {
            stroke: $simulation-component-nv-goal-points-stroke-color;
            fill: $simulation-component-nv-goal-points-fill-color;
        }
    }

    // fake legend
    //
    //

    .fake-legend {
        display: flex;
        width: 100%;

        @include breakpoint-md-up {
            line-height: 18px;
            width: 90%;
        }

        @include breakpoint-lg {
            margin-left: -15px;
        }

        @include breakpoint-xs {
            flex-wrap: wrap;
            padding-right: 2%;
            padding-left: 2%;
            padding-bottom: 2%;
        }

        .legend-item-column {
            display: inline-flex;
            flex-direction: column;
            flex-shrink: 0;

            @include breakpoint-xs {
                flex-direction: row;
            }
        }

        .legend-item-horizontal,
        .legend-item {
            display: inline-flex;

            .legend-circle,
            .legend-rect {
                display: inline-block;
                margin-right: 10px;
                margin-left: 15px;
                position: relative;
                width: 15px;
                min-width: 15px;

                @include breakpoint-xs {
                    width: 10px;
                    min-width: 10px;
                    margin-left: 7px;
                    margin-right: 4px;
                };
            }

            .legend-circle {
                border-radius: 15px;
                height: 15px;
                min-height: 15px;
                top: 3px;

                @include breakpoint-xs {
                    border-radius: 10px;
                    height: 10px;
                    min-height: 10px;
                    top: 7px;
                }
            }

            .legend-rect {
                height: 5px;
                top: 5px;

                @include breakpoint-xs {
                    height: 4px;
                    margin-right: 8px;
                    top: 8px;
                }
            }

            .legend-text {
                display: inline-block;
                font-size: $font-size-tiny;
                //word-wrap: break-word;

                @include breakpoint-xs {
                    font-size: $font-size-micro;
                }
            }

        }

        // Farben der Kreise
        .blue {
            background: $simulation-colors-blue-background;
            border: $simulation-colors-blue-border;
        }

        .green {
            background: $simulation-colors-green-background;
            border: $simulation-colors-green-border;
        }

        .grey {
            background: $simulation-colors-grey-background;
            border: $simulation-colors-grey-border;
        }

        // Farben der Rechtecke
        .dark-blue {
            background: $simulation-component-expected-development-color;
        }

        .orange {
            background: $simulation-component-payed-amount-color;
        }
    }

    .y-axis-legend {
        display: flex;
        justify-content: flex-end;
        padding-right: 6px;
    }
}
`