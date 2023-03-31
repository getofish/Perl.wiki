Was needing to look through a JSON file for a scan that was performed. This scan contained several points of information. Think something like a scan from a company like Tenable. The output file allowed me to see several points of data and I wanted a way to get this out clean.

#!/usr/bin/perl

use JSON::Parse 'parse_json';
use Getopt::Std;

our($opt_s, $opt_d, $opt_s);
getopts('sdf:');

# open the file
open(IN,"< $opt_f") || die "unable to find file: $opt_f";
seek(IN,0,SEEK_SET);
my $string = join('',<IN>);
close(IN);

my $doc;
$doc = parse_json($string);
foreach my $hr_entry (@{$doc})
{

	my $hr_report = $hr_entry->{assessment}{report};
	my $ar_findings = $hr_report->{findings};

	foreach my $finding (@{$ar_findings}) {
		my @line = ();
		push(@line,$hr_entry->{title});
		push(@line,$finding->{#use the search fields in your JSON file here});
		push(@line,$finding->{#use the search fields in your JSON file here});
		push(@line,$finding->{#use the search fields in your JSON file here});
		print join(',',@line);
		print "\n";
	}
}


Once this was done I ran the following in my perl shell

perl ##name of the script##.pl -f ##Jsonfile name#.json