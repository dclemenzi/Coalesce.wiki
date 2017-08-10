# Installation

Place cron jobs in /etc/cron.d/<name>. Content of the file should follow this syntax:

    *     *     *   *    *        command to be executed
    -     -     -   -    -
    |     |     |   |    |
    |     |     |   |    +----- day of week (0 - 6) (Sunday=0)
    |     |     |   +------- month (1 - 12)
    |     |     +--------- day of        month (1 - 31)
    |     +----------- hour (0 - 23)
    +------------- min (0 - 59)

http://www.adminschoice.com/crontab-quick-reference

# Puppet

    file { "${title}-job-sh":
      ensure  => file,
      path    => "/usr/share/ppas95-pgagent-3.4.1/<name>.sh",
      replace => 'yes',
      mode    => '0500',
      content => template('cron/cron_job.sh.erb'),
    }

    file { "${title}-job":
      ensure  => 'present',
      mode    => 644,
      path    => "/etc/cron.d/${title}",
      content => template( 'cron/job.erb' );
    }

https://forge.puppet.com/torrancew/cron
