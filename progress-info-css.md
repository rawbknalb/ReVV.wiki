`@charset "UTF-8";

@import '~modules/variables';
@import "~modules/breakpoints";

progress-info {
    color: $color-white;
    text-align: right;

    @include breakpoint-xs {
        color: $progress-info-color;
    }

    .questions {
        border-bottom: 1px solid $color-white;
    }

    %small-triangle {
        content: "";
        width: 297px;
        height: 215px;
        transform: rotate(-43.6deg);
        transform-origin: top left;
        position: absolute;
        top: 205px;
        left: 0;
    }

    .triangle::after {
        @extend %small-triangle;
        background-color: $progress-triangle-background;
        will-change: opacity;
    }

    .progress-bar-wrapper {
        @extend %small-triangle;
        width: 303px;
    }

    .progress-bar {
        height: 3px;
        background-color: $progress-background;
        transition: width linear 0.5s;
        margin-top: -3px;
        margin-left: -3px;
        width: 0%; // default width, will be set by ng-style
    }

    .content {
        z-index: 112;
    }

    .info-small,
    .triangle {
        z-index: 111;
        position: fixed;
        right: 0;
        bottom: 0;
        width: 215px;
        height: 205px;
        display: flex;
        align-items: flex-end;
        justify-content: flex-end;
        padding: 10px 18px;
        animation-timing-function: cubic-bezier(0.25, 0.1, 0.25, 1);
        animation-duration: 0.3s;
        opacity: 1;

        .ng-hide {
            opacity: 0;
        }

        &.ng-hide-add {
            animation-name: infoSmallFadeOut;
            opacity: 1;
            }

        &.ng-hide-remove {
            animation-name: infoSmallFadeIn;
            opacity: 0;
            }

        @keyframes infoSmallFadeOut {
            from { opacity: 1; }
            to { opacity: 0; }
        }

        @keyframes infoSmallFadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .counter {
            font-size: $progress-info-font-size;
        }

        .percentage-sign {
            font-size: $font-size-big;
        }

        .icon-progressbar {
            font-size: 27px;
            vertical-align: middle;
        }

    }

    .sidebar-triangle {
        &::after {
            content: "";
            width: 900px;
            background-color: $progress-triangle-background;
            transform: rotate(8deg);
            transform-origin: top left;
            position: absolute;
            bottom: -50px;
            left: 8px;
            top: -55px;

            @include breakpoint-xs {
                width: 100%;
                transform: rotate(0deg);
                left: 0;
                background: $progress-triangle-background-mobile;
            }
        }
    }

    .info-sidebar,
    .sidebar-triangle {
        z-index: 111;
        pointer-events: auto;
        position: fixed;
        right: 0;
        top: 0;
        width: 270px;
        bottom: 0;
        text-align: right;

        animation-timing-function: cubic-bezier(0.25, 0.1, 0.25, 1);

        @include breakpoint-xs {
            width: 100%;
            top: 5px;
            overflow-y: scroll;
        }

        &.ng-leave {
            animation-name: infoSlideOut;
            animation-duration: 0.3s;
        }


        &.ng-enter {
            animation-name: infoSlideIn;
            animation-duration: 0.8s;
        }

        @keyframes infoSlideOut {
            from { right: 0; }
            to { right: -376px; }
        }

        @keyframes infoSlideIn {
            from { right: -376px; }
            to { right: 0; }
        }

        .percentage {
            font-size: 88px;
            line-height: 111px;
            padding: 112px 33px 31px 0;

            @include breakpoint-xs {
                padding: 58px 28px 12px 0;
            }

            @include breakpoint-lg {
                padding: 0 30px 0 0;
            }
        }

        ul {
            list-style-type: none;
            margin-right: 30px;
            padding-right: 12px;
            padding-bottom: 10px;

            @include breakpoint-xs {
                margin-right: 38px;
                margin-left: 38px;
                padding-right: 12px;
            }

            li {
                padding-bottom: 15px;
                color: $color-white;
                opacity: 0.5;
                position: relative;

                &.active {
                    opacity: 1;
                }

                &.invisible {
                    display: none;
                }

                .icon-checkmark-info {
                    position: absolute;
                    right: -20px;
                    top: 2px;

                }
            }
        }

        .icon-close {
            position: absolute;
            right: 10px;
            bottom: 7px;
            font-size: 22px;
            padding: 10px;

            @include breakpoint-xs {
                right: 25px;
                top: 24px;
            }
        }
    }

    .progress-nav-bar-mobile {
        z-index: 12;
        position: absolute;
        font-size: 20px;
        top: $progress-nav-bar-mobile-top;
        right: $progress-nav-bar-mobile-right;
    }

    .progress-bar-head-mobile {
        z-index: 200;
        position: absolute;
        width: 100%;
        top: 0;
        left: 0;
        background-color: $progress-bar-percentage-not-answered-color;

        div {
            height: 5px;
            background-color: $progress-bar-percentage-answered-color;
            transition: width linear 0.5s;
            transition-property: width;
            transition-duration: 0.5s;
            transition-timing-function: linear;
            transition-delay: initial;
        }
    }

    .counter-mobile {
        color: $nav-bar-counter-mobile-color;
    }

    .questions-mobile {
        font-size: 16px;
        line-height: 15px;
    }

    .border-bottom {
        background-color: $color-white;
        height: 1px;
        width: 83%;
        margin-left: 8%;
        bottom: 52px;
        position: absolute;
    }

    .impressum {
        color: $color-white !important;
        padding-right: 42px;

        @include breakpoint-xs {
            padding-right: 50px;
            padding-bottom: 50px;
        }

        &::after {
            content: none;
        }
    }

    .progress-icon-mobile {
        color: $nav-bar-mobile-color;
        font-size: x-large;
    }
}
`