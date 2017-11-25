# Installation
As for any Mantis BT plugin:
1. Download and unzip the plugin archive under <yourMantisRoot>/plugins folder
1. In MantisBT go to page Manage > Manage Plugins and click the **Install** link for the "Workload" Plugin as shown below:
![Install link](https://github.com/mantisbt-plugins/workload/blob/master/wiki/install_2_3_X.png)

# Configuration
Once installed, you can click the **Workload** link to open the plugin configuration page as shown below:
![Workload link](https://github.com/mantisbt-plugins/workload/blob/master/wiki/config_link_2_3_X.png)

The plugin configuration page allows you to select:
* the percentage of higher remaining work to warn about
* the issue status threshold to warn about higher remaining work
* the percentage of lower progress to warn about
* the issue status threshold to warn about lower progress
* the custom fields for Estimated workload, Done workload and current progress
* the management threshold required to configure the status thresholds used in the analysis page of the plugin

## Custom fields selection
If no custom fields are configured in Mantis BT, the plugin configuration page displays by default the message "No string custom field found" as shown below:
![Default configuration view](https://github.com/mantisbt-plugins/workload/blob/master/wiki/config_default_2_3_X.png)

To create new custom fields in Mantis BT, go to page Manage > Manage Custom Fields and click the **New Custom Field** button after indicating the name of this new custom field. Once clicked, a new configuration page is opened as shown below:
![Custom field configuration page](https://github.com/mantisbt-plugins/workload/blob/master/wiki/config_custom_field_2_3_X.png)

> Two points of attention about custom fields configuration:
> * Please verify that each custom field is associated to the projects where you want to use the plugin.
> * Please verify that each custom field is displayed at the right issue state.
Otherwise you won't be able to change their values and/or see their value on the plugin pages.

Once you created some custom fields in MantisBT, we are able to select them in the plugin configuration page as shown below:
![Custom fields selection](https://github.com/mantisbt-plugins/workload/blob/master/wiki/config_select_custom_field_2_3_X.png)

# Usage
## Update workload / progress
You can edit the custom fields value for estimated workload / done workload / progress from the view issue details as shown below:
![Issue custom fields](https://github.com/mantisbt-plugins/workload/blob/master/wiki/issue_custom_field_2_3_X.png)

## Workload analysis
Go to Workload > Analysis to get the analysis result available for your projects as shown below:
![Workload analysis example](https://github.com/mantisbt-plugins/workload/blob/master/wiki/workload_analysis_2_3_X.png)

> Two points of attention about traceability analysis:
> * Please verify the project filter settings in order to view the correct analysis results
> * Please verify that the project you want to analyse as a correct roadmap (under Roadmap menu)
Otherwise you won't be able to see any analysis results.

## Remaining workload
Go to Workload > Remaining to get the remaining workload as shown below:
![Remaining workload](https://github.com/mantisbt-plugins/workload/blob/master/wiki/workload_remaining_2_3_X.png)

You could filter the remaining workload by project, product version, issue identifier and issue handler.

> Three points of attention about requirements traceability matrix:
> * Please verify the project filter settings in order to view the correct remaining workload
> * Please verify the filter you applied
> * Please verify that the project you want to analyse as a correct roadmap (under Roadmap menu)
Otherwise you won't be able to see any remaining workload.

## Change log
Go to Workload > Change log to get the workload of past projects as shown below:
![Change log](https://github.com/mantisbt-plugins/workload/blob/master/wiki/workload_change_2_3_X.png)

You could filter the workload by project, product version, issue identifier and issue handler.

> Three points of attention about requirements traceability matrix:
> * Please verify the project filter settings in order to view the correct workload
> * Please verify the filter you applied
> * Please verify that the project you want to analyse as a correct roadmap (under Roadmap menu)
Otherwise you won't be able to see any workload.