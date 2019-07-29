(({library(stringr)}))

(({ps_f11_B@sam_data[['id_day_diet']] <-}))
  (({ps_f11_B@sam_data[["pig_id_time"]] %>% str_replace(pattern = '_R1.fastq.gz', replacement = '')}))
