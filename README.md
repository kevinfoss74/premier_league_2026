# premier_league_2026
Data analysis of the Premier League using official data up to the current season, focusing on goals for and against, matches won, points, and overall performance indicators to evaluate team strength and trends.
Question 1 (ofensiv)
Which teams have the highest offensive output, and how are goals distributed among them?


select team_name,
      sum(case when event_type = 'goal' then 1 else 0 end) as goals 
from teams
left join match_events on teams.team_id = match_events.team_id
group by team_name
order by goals desc





Question 2 (disciplina)
Which teams are the most undisciplined, and how can they be classified by discipline level?



select team_name,
sum(case when event_type in ('yellow_card', 'red_card') then 1 else 0 end) as cards,
 case
      when  sum(case when event_type in ('yellow_card', 'red_card') then 1 else 0 end) >= 7 then 'high'
      when sum(case when event_type in ('yellow_card', 'red_card') then 1 else 0 end)  between 2 and 6 then 'medium'
      else 'low'
      end as discipline
from teams
left join match_events on teams.team_id = match_events.team_id
group by team_name
order by cards desc
