Welcome to the ReVV wiki!
`import * as angular from 'angular';
import * as d3 from 'd3';
import * as moment from 'moment';
import * as nvd3 from 'nvd3';

import { InvestmentGoal } from 'models/investment-goal';
import { AnlagezielService } from 'services/anlageziel.service';
import Simulation from 'models/simulation';
import SimulationMapper from './simulation.component.mapper';
import { IEnvConfig } from 'models/config/environment-config';
import d3locale from './simulation.component.d3locale';
import 'nvd3css';

class Tooltip {
    expectedAmount: string;
    expectedAmountAt: string;
}

class SimulationController {

    public investmentGoal: InvestmentGoal;
    public loader = true;
    public showErrorText = false;
    public tooltip: Tooltip;

    private chart;
    private simulation: Simulation;
    private isTooltipOverlapping: boolean = false;
    private highlightPoint = [{ x: 0, y: 0 }];
    private isPhoneRendered = false;

    static $inject = ["$log", "$timeout", "$translate", "$window", "$element", "anlagezielService", "ENV", "matchmedia", '$scope'];

    constructor(private $log: angular.ILogService,
        private $timeout: angular.ITimeoutService,
        private $translate: any,
        private $window: any,
        private $element: angular.IRootElementService,
        private anlagezielService: AnlagezielService,
        private ENV: IEnvConfig,
        private matchmedia: any,
        private $scope: ng.IScope) {
    }

    $postLink() {
        this.$window.addEventListener('resize', () => {
            if ((this.matchmedia.isPhone() && !this.isPhoneRendered)
                || (!this.matchmedia.isPhone() && this.isPhoneRendered)) {
                this.createChart();
                this.isPhoneRendered = this.matchmedia.isPhone();
            }

            if (this.simulation) {
                this.renderSimulation(this.simulation);
            }
        });
    }

    private createChart() {
        this.chart = nvd3.models.lineChart()
            .options({ rightAlignYAxis: true })
            .margin({ top: 10, left: 5, right: this.matchmedia.isPhone() ? 30 : 80, bottom: this.matchmedia.isPhone() ? 20 : 40 })  // Adjust chart margins to give the x-axis some breathing room.
            .useInteractiveGuideline(true)  // We want nice looking tooltips and a guideline!
            .showLegend(false)      // Don't show default legend.
            .showYAxis(true)        // Show the y-axis
            .showXAxis(true)        // Show the x-axis
            .noData('');            // Don't show 'No data available.' while loading

        if (this.matchmedia.isPhone()) {
            this.chart.yAxis.tickFormat((d) => d3locale.numberFormat("")(d / 1000));
        } else {
            this.chart.yAxis.tickFormat(d3locale.numberFormat("$,"));
        }

        this.chart.xAxis.tickFormat((d) => d3locale.timeFormat("%b '%y")(new Date(d)));

        this.chart.interactiveLayer.tooltip.contentGenerator((p) => {
            // Make sure the update is in the digest cycle
            this.$timeout(() => this.tooltipGenerator(p), 50);
            return null;
        });


        d3.select(this.$element[0]).select('svg')
            .datum([])
            .call(this.chart);
    }

    $onChanges(changesObj: any) {
        if (!this.investmentGoal) {
            // might be initially undefined
            return;
        }
        if (changesObj.simulation && changesObj.simulation.currentValue) {
            this.loader = true;
            if (!this.chart) {
                this.createChart();
            }
            this.renderSimulation(this.simulation);
            this.loader = false;
        }
    }

    /**
     * checks, if the tooltip must be placed under the goal-line
     */
    public getTooltipExtClass(): String {

        // check only once a time for showing low. In all other cases the tooltip
        // can be shown low
        if (this.isTooltipOverlapping) {
            return "low";
        }

        // find first goal line -> its the amount line
        let goal_line: any = d3.select('.nv-goal-lines').node();
        let goal_point: any = d3.select('.nv-goal-points').node();
        let tooltip: any = d3.select('.tooltip-container-text').node();

        if (goal_point != null) {
            // use goal point for height detection
            goal_line = goal_point;
        }

        // one of the two elements are not shown. Therefore nothing to do.
        if (goal_line == null || tooltip == null) {
            return "";
        }

        let goal_line_rect = goal_line.getBoundingClientRect();
        let tooltip_rect = tooltip.getBoundingClientRect();

        // check overlapping
        if (goal_line_rect.top > tooltip_rect.top
            && goal_line_rect.top < tooltip_rect.bottom + 20) {
            this.isTooltipOverlapping = true;
            return "low";
        }

        return "";
    }

    private removeStaticLabels() {
        d3.selectAll('.nv-area').remove();
        d3.selectAll('.nv-goal-points').remove();
        d3.selectAll('.nv-goal-lines').remove();
        d3.selectAll('.nv-target-year').remove();
        d3.selectAll('.nv-target-amount').remove();
        d3.selectAll('.nv-goal-text').remove();
        d3.selectAll('.nv-expected-amount').remove();
        d3.selectAll('.nv-expected-amount-at').remove();
    }

    private tooltipGenerator(pointDataEvent: any) {

        const amount: number = pointDataEvent.series[4].value;
        const investedAmount: number = pointDataEvent.series[3].value;
        this.tooltip = this.getToolTipContent(amount, investedAmount, pointDataEvent.value);
    }

    private getToolTipContent(amount: number, investedAmount: number, amountAt: any) {

        return {
            expectedAmount: d3locale.numberFormat('$,.0f')(amount),
            expectedAmountAt: d3locale.timeFormat('%B %Y')(amountAt)
        };
    }

    private calculateYMaxForAllPortfolios(simulationDataSeries: any) {
        let targetAmount = this.investmentGoal.targetAmount;
        let yMax = d3.max(simulationDataSeries, (s: any) => d3.max(s.values, (v: any) => (v.y)));

        yMax = d3.max([targetAmount, yMax]);

        // round up to next 5000 number (e.g. 93601 to 95000)
        yMax = 5000 * Math.ceil(yMax / 5000);

        return yMax;
    }

    private drawTargetYearLabel() {
        const targetYearMonth = this.investmentGoal.targetYearMonth;
        if (!targetYearMonth) {
            return;
        }
        const targetYear = moment(targetYearMonth).format("YYYY");

        this.$translate('SIMULATION_TARGET_YEAR', { targetYear: targetYear }).then((label) => {
            const x = this.chart.xScale()(moment(targetYearMonth).toDate());

            // get the chart to extract height of the chart area
            const y = this.chart.yScale()(0);

            d3.select("#simulationCharts").selectAll('.nv-linesWrap').selectAll('text.nv-target-year')
                .data([{ x: x - 40, y: y }])
                .enter()
                .append('g')
                .attr('transform', (d) => {
                    let translate = 'translate(' + d.x + ', ' + d.y + ')';
                    return translate + ' rotate(-90)';
                })
                .append('text')
                .attr('class', 'nv-target-year')
                .attr('x', 15)
                .attr('y', 22)
                .text(label);
        });
    }

    private drawTargetAmountLabel() {
        const amount = this.investmentGoal.targetAmount;
        if (!amount) {
            return;
        }

        this.$translate('SIMULATION_TARGET_AMOUNT', { amount: amount }).then((label) => {
            const data = [{ x: 5, y: this.chart.yScale()(amount) }];
            d3.select("#simulationCharts").selectAll('.nv-linesWrap').selectAll('text.nv-target-amount')
                .data(data)
                .enter()
                .append('text')
                .attr('class', 'nv-target-amount')
                .text(label)
                .attr('x', (d) => d.x + 10)
                .attr('y', (d) => d.y < 40 ? d.y + 20 : d.y - 10);
        });
    }


    private drawInvestmentGoalLines(simulation: Simulation, yMax: number) {

        const lineData = [];

        let targetDate = moment(this.investmentGoal.targetYearMonth).toDate();
        if (this.investmentGoal.targetYearMonth) {
            lineData.push([
                { y: 0, x: targetDate },
                { y: yMax, x: targetDate }
            ]);
        }

        if (this.investmentGoal.targetAmount > 0) {
            lineData.push([
                {
                    y: this.investmentGoal.targetAmount,
                    x: new Date()
                },
                {
                    y: this.investmentGoal.targetAmount,
                    x: moment().add(simulation.values.length - 1, 'months').toDate()
                }
            ]);
        }

        const pointData = [];
        let investmentTime = this.investmentGoal.targetYearMonth ? targetDate : 0;
        if (this.investmentGoal.targetAmount > 0 && investmentTime > 0) {
            pointData.push({
                cx: targetDate,
                cy: this.investmentGoal.targetAmount,
                r: 9,
                class: 'nv-goal-points-planned'
            });
        }

        let lineClass = 'nv-goal-lines';

        let hasSparziel = this.investmentGoal.targetYearMonth && this.investmentGoal.targetAmount;

        let isTargetOfftrack = this.simulation.getOffTrackType() === 0 ? false : true;

        if (hasSparziel && !isTargetOfftrack) {

            lineClass += ' nv-goal-lines-success';

            if (pointData.length > 0) {
                pointData[0].class += ' nv-goal-points-success';
            }

            d3.select("#simulationCharts").selectAll('.nv-linesWrap')
                .classed('nv-goal-success', true);
        } else {
            d3.select("#simulationCharts").selectAll('.nv-linesWrap')
                .classed('nv-goal-success', false);
        }

        const line = d3.svg.line()
            .x((data: any) => this.chart.xScale()(data.x))
            .y((data: any) => this.chart.yScale()(data.y));


        // Fadenkreuz zeichnen
        d3.select("#simulationCharts").selectAll('.nv-linesWrap').selectAll('path.nv-goal-lines')
            .data(lineData)
            .enter()
            .append('path')
            .attr('class', lineClass)
            .attr('d', line)
            .attr("stroke", "black")
            .attr("stroke-width", 2)
            .attr("stroke-dasharray", "5, 5");

        d3.select("#simulationCharts").selectAll('.nv-linesWrap').selectAll('circle.nv-goal-points')
            .data(pointData)
            .enter()
            .append('circle')
            .attr('class', (d) => 'nv-goal-points ' + d.class)
            .attr('cx', (d) => {
                return this.chart.xScale()(d.cx);
            })
            .attr('cy', (d: any) => {
                return this.chart.yScale()(d.cy);
            })
            .attr('r', (d) => d.r);

        this.drawTargetAmountLabel();
        this.drawTargetYearLabel();
    }

    private drawSurfaces() {
        const chart = this.chart;
        const area = d3.svg.area()
            .interpolate(chart.interpolate())
            .x((v: any) => chart.xScale()(v.x))
            .y0(function(v: any) {
                if (!v.invert) {
                    return chart.yScale()(v.y) + 1.5;
                } else {
                    return chart.yScale()(v.y) - 1.5;
                }
            })
            .y1(function(v: any) {
                if (!v.invert || v.darken) {
                    return chart.yScale()(v.y0) - 1.5;
                } else {
                    return chart.yScale()(v.y0) + 1.5;
                }
            });

        d3.selectAll('.nv-group').selectAll('path.nv-area')
            .data(d => d.isArea ? [d.values] : [])
            .enter()
            .insert('path', ':first-child')
            .classed('nv-area', true)
            .classed('nv-area-optimistic', (d: any) => d[0].darken)
            .attr('d', area);
    }

    private renderSimulation(simulation: Simulation) {

        this.isTooltipOverlapping = false;
        this.showErrorText = false;
        let data = new SimulationMapper(simulation).toNVD3Model();

        const yMax = this.calculateYMaxForAllPortfolios(data.graphsToBeDisplayed);

        d3.select(this.$element[0]).select('.wrapper svg.chart').datum(data.graphsToBeDisplayed);

        // timeout promise is needed, because of flickering when using the elementMouseout event
        let highlightTimeoutPromise: angular.IPromise<any> = null;


        //
        // draw hover point.
        // When animited, the highlight area is moving smoothly during enter or exit the area
        //
        this.chart.lines.highlightPoint = (i, pointIndex, notAnimate) => {

            try {
                if (data.graphsToBeDisplayed && data.graphsToBeDisplayed.length && data.graphsToBeDisplayed[i] && data.graphsToBeDisplayed[i].highlight) {

                    let pointData = data.graphsToBeDisplayed[i].values[pointIndex];
                    this.highlightPoint[0] = {
                        x: this.chart.xScale()(pointData.x),
                        y: this.chart.yScale()(pointData.y)
                    };

                    if (this && this.$element && this.$element[0]) {
                        const selection = d3.select(this.$element[0])
                            .selectAll('.wrapper svg.chart .nv-lineChart').selectAll('.nv-highlight-point')
                            .data(this.highlightPoint);

                        selection.enter()
                            .append('circle')
                            .attr('class', 'nv-highlight-point')
                            .attr('r', '6');

                        selection.data(this.highlightPoint);

                        selection
                            .attr('cx', function(d: any) {
                                return d.x;
                            })
                            .attr('cy', function(d: any) {
                                return d.y;
                            })
                            .classed('smooth', !notAnimate);
                        //
                        // draw white area
                        //
                        const chartArea = d3.select(this.$element[0]).select('.wrapper svg.chart .nv-lineChart .nv-background');
                        const chartAreaRect = chartArea.select('rect');

                        // stop deleting hightlight, if deleting is triggered
                        this.$timeout.cancel(highlightTimeoutPromise);

                        // then create new...
                        chartArea
                            .selectAll('.nv-highlight-passive-area')
                            .data(this.highlightPoint)
                            .enter()
                            .append('rect')
                            .attr('class', 'nv-highlight-passive-area')
                            .attr('height', chartAreaRect.attr('height'));

                        chartArea
                            .selectAll('.nv-highlight-passive-area')
                            .data(this.highlightPoint)
                            .attr('x', function(d: any) { return d.x; })
                            .attr('width', function(d: any) { return _.toNumber(chartAreaRect.attr('width')) - d.x; })
                            .classed('smooth', !notAnimate);
                    }
                }
            } catch (e) {
                this.$log.debug(e);
            }
        };

        const setDefaultHightlight = () => {
            try {
                // default target time is in 15 years
                let targetTimeInMonths = 12 * 15;
                this.chart.lines.highlightPoint(4, targetTimeInMonths, false);

                if (data.graphsToBeDisplayed.length >= 4) {
                    // retrieve tooltip values
                    let amountData = data.graphsToBeDisplayed[4].values[targetTimeInMonths];
                    let investedAmountData = data.graphsToBeDisplayed[3].values[targetTimeInMonths];
                    // show tooltip
                    this.tooltip = this.getToolTipContent(amountData.y, investedAmountData.y, amountData.x);
                }
            } catch (e) {
                this.$log.debug(e);
            }
        };

        // make scale end at next 5000 step
        this.chart.forceY([0, yMax]);
        this.chart.update();

        d3.selectAll('.nv-linesWrap')
            .classed('nv-goal-success', simulation.feasibility.feasibility > simulation.feasibility.feasibilityThreshold);

        this.removeStaticLabels();
        this.drawSurfaces();
        this.drawInvestmentGoalLines(simulation, yMax);

        // re-order the nv-backgroound to bring this elements (highlight area to the top)
        d3.select(this.$element[0]).select('svg.chart .nv-lineChart .nv-background').each(function() {
            this.parentNode.appendChild(this);
        });

        // d3.select('.wrapper svg.chart').on("mouseout", () => {
        this.chart.interactiveLayer.dispatch.on('elementMouseout', () => {
            let tooltips = document.getElementsByClassName("nvtooltip");
            if (tooltips.length) {
                angular.forEach(tooltips, (element) => {
                    angular.element(element).css('display', 'none');
                });
            }
            // cancel existing timeout, if existing timeout has not finished
            this.$timeout.cancel(highlightTimeoutPromise);

            // then start new timeout
            highlightTimeoutPromise = this.$timeout(() => {
                // check if target (year or amount) is not defined
                if (!this.investmentGoal.targetYearMonth || !this.investmentGoal.targetAmount) {
                    // default highlight invest expectation in 15 years, but only when no target amount is defined
                    setDefaultHightlight();
                } else {
                    // in all other cases remove the hightlight
                    d3.selectAll('.nv-highlight-point').remove();
                    d3.selectAll('.nv-highlight-passive-area').remove();

                    // remove tooltip too
                    this.tooltip = null;
                }
            }, 200);
        });

        // default highlight invest expectation in 15 years, but only when no target amount is defined
        if (!this.investmentGoal.targetYearMonth || !this.investmentGoal.targetAmount) {
            setDefaultHightlight();
        }
    }
}

export const SimulationComponent: angular.IComponentOptions = {
    template: componentTemplate,
    controller: SimulationController,
    bindings: {
        investmentGoal: '<',
        simulation: '<'
    }
};
`
