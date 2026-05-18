Bronze Bucket Name :- yt-data-pipeline-bronze-eu-west-3-dev
Silver Bucket Name:- yt-data-pipeline-silver-eu-west-3-dev
Gold Bucket Name:- yt-data-pipeline-gold-eu-west-3-dev
Script bucket:- yt-data-pipeline-script-eu-west-3-dev

SNS ARN -
arn:aws:sns:eu-west-3:118308531302:yt-data-pipeline-alerts-dev:2ec0541a-2d8f-44bb-9f65-36708dac974a
glue bronze:- yt_pipeline_bronze_dev
glue silver: yt_pipeline_silver_dev
glue Gold: yt_pipeline_gold_dev

--bronze_database yt_pipeline_bronze_dev
--bronze_table raw_statistics
--silver_bucket yt-data-pipeline-silver-eu-west-3-dev
--silver_database yt_pipeline_silver_dev
--silver_table clean_statistics
